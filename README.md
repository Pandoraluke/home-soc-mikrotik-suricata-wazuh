# Home SOC Lab: MikroTik Firewall + Suricata IDS + Wazuh SIEM

A hands-on home security lab built from scratch. A MikroTik hEX acts as a hardened firewall, mirrors its traffic to a Suricata IDS, and sends its firewall logs to a Wazuh SIEM. A Kali Linux VM plays the attacker, and every detection ends up in one dashboard.

![Home SOC dashboard in Wazuh](images/14-home-soc-dashboard.png)

**What this project shows**

- Hardening a router and a Windows host with least privilege
- Writing, ordering and debugging firewall rules (RouterOS)
- Network traffic mirroring (TZSP) into an IDS
- Suricata IDS with ET Open rules and custom rules
- Wazuh SIEM with custom decoders, custom rules and alert tuning
- Testing detections with real attacks from Kali, and troubleshooting what broke

---

## Architecture

```mermaid
flowchart LR
    ISP[Internet] --- B311[Huawei B311 4G router<br/>192.168.8.0/24]
    B311 ---|ether1 WAN| HEX[MikroTik hEX firewall<br/>192.168.88.1]
    HEX ---|LAN 192.168.88.0/24| PC[Windows PC<br/>192.168.88.254<br/>WinBox + VMware]
    subgraph VMware on the Windows PC
        UBU[Ubuntu 24.04<br/>192.168.88.50<br/>Suricata + Wazuh]
        KALI[Kali Linux<br/>192.168.88.251<br/>attacker]
    end
    PC --- UBU
    PC --- KALI
    HEX -. TZSP mirror UDP 37008 .-> UBU
    HEX -. syslog UDP 514 .-> UBU
    KALI -. attacks .-> HEX
```

**Data flow:** the hEX sniffer streams LAN traffic over TZSP to Ubuntu. `tzsp2pcap` unwraps it and replays it onto a dummy interface `tzsp0`, where Suricata inspects it. Suricata writes alerts to `eve.json`. At the same time, the hEX sends its firewall drop logs over syslog. Wazuh reads both sources, decodes them and shows alerts in its dashboard.

---

## Components

| Item | Role | Notes |
| --- | --- | --- |
| MikroTik hEX (RB750Gr3), RouterOS 6.47.8 | Firewall, TZSP traffic mirror, syslog source | LAN 192.168.88.0/24, ether1 = WAN |
| Huawei B311 4G router | Internet uplink | Its network (192.168.8.0/24) is the hEX's WAN side |
| Windows PC, 32 GB RAM | Management host and VM host | WinBox, VMware Workstation |
| VMware Workstation | Hypervisor | Both VMs **bridged**, VMnet0 bridged to the Ethernet card (not Wi-Fi), so the VMs sit directly on the hEX LAN |
| Ubuntu 24.04 VM (4 cores, 12 GB RAM, 80 GB) | Suricata 8.0.8 + Wazuh 4.14 all-in-one | Static IP 192.168.88.50 via DHCP static lease |
| Kali Linux VM (4 cores, 8 GB RAM, 80 GB) | Attacker | Bridged, 192.168.88.251 |
| tzsp2pcap + tcpreplay | Unwraps the TZSP stream | Runs as `tzsp-bridge.service` |

---

## Phase 1: Host hardening (Windows)

- Reviewed every inbound and outbound rule in Windows Defender Firewall and disabled or tightened anything not needed (least privilege: no program gets inbound connections unless it needs them).
- `winbox.exe` is allowed inbound only from 192.168.88.0/24.

## Phase 2: Firewall (MikroTik hEX)

### Basic hardening

- Created a personal admin account and **removed the default `admin` user**.
- Disabled unused services: telnet, ftp, api, api-ssl, www-ssl. Later, after an nmap scan, also disabled the bandwidth-test server and limited WebFig (www) to my PC.
- Used **Safe Mode** for every change, so a mistake that cuts off access rolls back automatically.

![IP services](images/01-ip-services.png)
![User list](images/04-user-list.png)

### Management access only from my PC

WinBox (8291), SSH (22) and WebFig (80, added after the nmap scan) are allowed only from a `management` address list:

```
/ip firewall address-list add list=management address=192.168.88.254 comment="MY PC"
/ip firewall filter add chain=input protocol=tcp dst-port=22,80,8291 src-address-list=management action=accept comment="Allow WinBox+SSH from management"
/ip firewall filter add chain=input protocol=tcp dst-port=22,80,8291 action=drop log=yes log-prefix="MGMT-DROP: " comment="drop WinBox+SSH from everyone else"
```

**Tested:** connecting from the PC raised the allow rule's counter (0 → 1 packet, 52 B). With the allow rule disabled, the connection timed out, so the drop rule works. Later, Kali (not in the list) was blocked and logged.

![Management rules](images/02-management-rules.png)

### Logging drops from the internet

```
/ip firewall filter add chain=input in-interface-list=!LAN action=log log-prefix="WAN-DROP: " comment="log before drop"
```

This rule must sit **directly above** the default `drop all not coming from LAN` rule (see Troubleshooting).

![WAN drop log](images/05-wan-drop-log.png)

### Blocking a site for the LAN

```
/ip firewall address-list add list=blocked address=index.hr comment="test block"
/ip firewall filter add chain=forward src-address=192.168.88.0/24 dst-address-list=blocked action=reject reject-with=icmp-network-unreachable comment="block sites in list"
```

`reject` instead of `drop` gives clients an immediate error instead of a timeout. The rule worked and was disabled after the test.

Full configs: [`configs/my-firewall-v1.rsc`](configs/my-firewall-v1.rsc) (before the logging fix) and [`configs/my-firewall-v2.rsc`](configs/my-firewall-v2.rsc) (after).

## Phase 3: IDS and SIEM

### Traffic mirroring (hEX → Ubuntu)

```
/tool sniffer set filter-interface=bridge streaming-enabled=yes streaming-server=192.168.88.50 filter-stream=yes
/tool sniffer start
```

On Ubuntu, `tzsp-bridge.service` (systemd) runs `tzsp2pcap -f | tcpreplay` into a dummy interface `tzsp0`. Verified with `tcpdump`: TZSP packets arrive on UDP 37008 with 0 drops, and normal LAN traffic appears on `tzsp0`.

### Suricata

- Suricata 8.0.8 from the OISF stable PPA, **53,740 ET Open rules** via `suricata-update`.
- `suricata.yaml`: `HOME_NET` = 192.168.88.0/24, af-packet on `tzsp0`, `checksum-checks: no` (replayed packets have checksums Suricata would otherwise reject).
- Custom rules in `local.rules` (sids 9000001 to 9000003), e.g. `LAB ICMP ping to LAN`.
- A systemd override makes Suricata start after `tzsp-bridge.service`, because `tzsp0` must exist first.

![First Suricata alert](images/06-first-suricata-alert.png)

### Wazuh

- Wazuh 4.14 all-in-one on the same VM. A VMware snapshot was taken before installing.
- `ossec.conf` reads Suricata's `eve.json` and syslog (UDP 514) from the hEX.
- hEX remote logging (firewall, account, critical topics) with `bsd-syslog=yes`.
- Custom decoder `mikrotik-fw` and custom rules:

| Rule | Level | What it does |
| --- | --- | --- |
| 100100 | 5 | hEX firewall drop (WAN-DROP / MGMT-DROP), with source and destination decoded |
| 100101 | 10 | 20+ drops from the same IP within 30 s: possible port scan |
| 100110 | 10 | Suricata alert from a custom `LAB` rule |
| 100111 | 0 | Suppresses "SURICATA STREAM" noise caused by replayed mirrored traffic |

![Wazuh: MikroTik drops](images/08-wazuh-mikrotik-drops.png)
![Wazuh: Suricata alert](images/09-wazuh-suricata-alert.png)


---

## Tests

| Test | Expected | Result |
| --- | --- | --- |
| WinBox from the management PC | Allowed, counter rises | ✅ 0 → 1 packet, 52 B |
| WinBox with the allow rule disabled | Dropped | ✅ Timed out |
| Open index.hr from the LAN | Rejected | ✅ Blocked |
| WAN drop logging (after fix) | Entries logged | ✅ DHCP and NetBIOS broadcasts from the B311 side logged |
| Ping 192.168.88.1 from the PC | Custom Suricata rule fires | ✅ `LAB ICMP ping to LAN` |
| Kali `nc` to 192.168.88.1:8291 | Blocked and visible in Wazuh | ✅ MGMT-DROP → rule 100100 |
| Kali joins the LAN (DHCP) | Not planned | ✅ ET Open: "Possible Kali Linux hostname in DHCP Request" |
| nmap SYN scan (`-sS`, top 1000) from Kali against the hEX | Scan detected and logged | ✅ Suricata `LAB Possible TCP SYN scan`; MGMT-DROP logged on 22 and 8291 (filtered) |
| nmap service/version scan (`-sV -sC`) after hardening | Detected; fewer open services | ✅ Caught by Suricata and the firewall. Port 2000 closed, port 80 `tcpwrapped` |
| Default ping sweep (`nmap -sn`, as root) | ICMP rule 9000003 fires | ❌ Evaded: nmap used ARP on the local subnet, so no ICMP was sent |
| Forced ICMP sweep (`nmap -sn -PE --send-ip 192.168.88.0/24`) | ICMP rule fires | ✅ `LAB` ICMP alert fired (for .1, the hardware-switching blind spot hides the rest) |

![Kali blocked, syslog received](images/07-mgmt-drop-syslog.png)

### Finding from the SYN scan: two services open that shouldn't be

The scan showed **port 80 (WebFig) open to the whole LAN** and **port 2000 (bandwidth-test server)** open. Neither was needed, so I hardened them and rescanned:

```
/tool bandwidth-server set enabled=no
/ip service set www address=192.168.88.254/32
```

![nmap SYN scan](images/10-nmap-syn-scan.png)
![Rescan after hardening](images/11-hardening-after-scan.png)

The service scan (`-sV -sC`) confirmed the fix: port 2000 is closed and port 80 shows as `tcpwrapped`, because the service address restriction drops the connection. To hide port 80 completely, I added it to both management rules (`dst-port=22,80,8291`), so only my PC can reach it.

![nmap service scan](images/12-nmap-service-scan.png)
### Ping sweep: an evasion I didn't expect

A default nmap ping sweep uses ARP and evaded my ICMP rule. Only a forced ICMP sweep was detected. On a local subnet, nmap run as root discovers hosts with ARP requests instead of pings, and ARP is not IP traffic, so an ICMP signature never sees it.

Bonus finding: the ARP sweep found 4 hosts, but the ICMP sweep only 3. My Windows PC (.254) ignores pings, because its firewall is on the Public profile from the Phase 1 hardening. The hardening is visible to an attacker's scan.

![Ping sweep](images/13-ping-sweep.png)

---

## Troubleshooting: what broke and how I fixed it

1. **WAN drops were never logged.** The log rule was at the bottom of the input chain, below `drop all not coming from LAN`. Rules match top to bottom and stop at the first match, so the drop rule caught all 510 packets first. **Fix:** moved the log rule directly above the drop rule. Entries appeared within minutes.

   ![Filter stats before the fix](images/03-filter-stats.png)
2. **Misleading rule comment.** The accept rule was commented "drop…". Renamed it, because clear comments matter when reading rules under pressure.
3. **testmynids.org didn't trigger Suricata.** My ISP's filter answered with an HTTP 307 redirect, so the test payload never reached the LAN. **Workaround:** ET Open was proven by a real detection (the Kali DHCP alert), and the attack tests run inside the LAN.
4. **Suricata warning on rule 9000002** ("SYN-only… w/o direction specified"). **Fix:** added `flow:to_server;`.
5. **RouterOS rejected `remote-protocol`** in the syslog action (not available on 6.47). **Fix:** `bsd-syslog=yes`.
6. **Wazuh: "No decoder matched".** Wazuh's pre-decoder moves the log prefix (`MGMT-DROP`) into `program_name`, so a prematch on the message never matched. **Fix:** match `<program_name>WAN-DROP|MGMT-DROP</program_name>` in the parent decoder, with a pcre2 child decoder for the fields.
7. **Wazuh: "Too many fields for JSON decoder"** from Suricata stats events. **Fix:** `analysisd.decoder_order_size=1024` in `local_internal_options.conf`.
8. **Dashboard flooded with "SURICATA STREAM" alerts.** Replayed traffic looks like broken TCP streams. **Fix:** suppression rule 100111.

---

## Lessons learned

- **Rule order is everything.** A correct rule in the wrong position does nothing.
- **Logs are mostly noise.** Turning on logging gave me broadcasts, not attacks. A SIEM is valuable because it filters and correlates, and tuning is part of the job.
- **Attackers don't have to use the protocol your rule expects.** An ICMP rule misses an ARP sweep. Detection needs to cover the technique, not one packet type.
- **Test against real data.** The decoder only worked once I captured a real log line with `tcpdump` instead of guessing the format.
- **Safe Mode and snapshots** made it safe to experiment.
- **Mirroring has limits.** The hEX only sees traffic that passes its CPU. Traffic between LAN devices is switched in hardware and never mirrored, so a ping from Kali to another LAN host goes unseen. Only traffic to the router itself (192.168.88.1) or out to the internet is inspected. A managed switch with a SPAN port would close this blind spot.

## Next steps

- Update RouterOS to the latest version.
- Limit WinBox and SSH with "Available From" as a second layer.
- AI alert triage: a local LLM that summarizes Wazuh alerts.
- A honeypot on a cloud VPS feeding the same SIEM.

## Repository layout

```
README.md
configs/
  my-firewall-v1.rsc
  my-firewall-v2.rsc
images/
  01-ip-services.png ... 14-home-soc-dashboard.png
```
