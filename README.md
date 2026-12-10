# Home SOC Lab — build notes

Personal home lab that simulates a small company with its own SOC team, built to learn the full SOC toolset hands-on (SIEM, EDR/XDR, NDR, detection engineering and alert triage).

These notes keep the real **private** lab IPs (RFC1918 — `192.168.x` / `10.x`, not reachable from the internet). The AD domain is shown as the reserved internal name `corp.home.arpa`. Passwords, tokens and keys are never written here.

## Target architecture

![Home SOC lab — target architecture](screenshots/lab-target.png)

- Started: 2026-12-07
- Last update: 2026-12-09
- Editable source of the diagram above: `lab-target.drawio` (kept up to date as the lab grows).

---

## Evidence — NDR, XDR and detection working end to end

**1. NDR — Zeek logs in Elastic.** The sensor ships Zeek `zeek.http` events into Elastic, giving network visibility over the LAN and DMZ.

![Zeek NDR logs in Discover](screenshots/01-zeek-ndr-logs.webp)

**2. Detection engineering — prebuilt rules enabled.** 127 High/Critical Elastic Security rules enabled (Windows + Elastic Defend tags, plus External Alerts for the Suricata/Zeek NDR layer). All rules run clean on the 8 GB Elastic VM.

![Enabled detection rules](screenshots/02-detection-rules-enabled.png)

**3. XDR — Elastic Defend prevents and tells the story.** A simulated credential-dumping attack (Atomic Red Team T1003.001) on `pc-01`: Elastic Defend blocked every payload and raised Malware Prevention alerts. The analyzer shows the full process tree `WindowsTerminal.exe → powershell.exe → payload`.

![Malware Prevention — process-tree analyzer](screenshots/03-malware-prevention-analyzer.png)

**4. Alert triage — grouping to cut the noise.** Alerts grouped by `process.parent.name` collapse 99 raw alerts into two stories: the EDR malware chain and the NDR (Suricata) External Alerts group.

![Alert triage by grouping](screenshots/04-alerts-triage-grouping.png)

**5. Threat-intel enrichment — VirusTotal verdict.** The blocked payload's SHA-256 enriched on VirusTotal: 46/71 vendors flag it malicious (`trojan.leonem`), confirming the detection as a true positive (authorized test).

![VirusTotal verdict 46/71](screenshots/05-virustotal-verdict.png)

---

## 1. Goal

Run the lab like a company with a SOC team, so the full SOC toolset can be learned hands-on:

| Area | Tools |
|---|---|
| SIEM | Elastic, Wazuh |
| EDR / XDR | Elastic Defend |
| NDR | Suricata + Zeek |
| DFIR | Velociraptor |
| Case management | DFIR-IRIS |
| Threat intel | MISP |
| SOAR / Automation | Shuffle, n8n |

Attacks come from Kali, Atomic Red Team and Caldera.

## 2. Host

| Item | Value |
|---|---|
| CPU / RAM | 8 cores / 32 GB |
| Hypervisor | VMware Workstation on Windows 11 |
| Home network | Wi-Fi 192.168.1.0/24, router 192.168.1.1 |
| Budget | Not everything runs at once. Host takes about 6 GB, so about 26 GB is left for VMs |

## 3. Main decision: keep every existing IP

The user knows the current IPs by heart and has browser bookmarks for them.
**No existing IP gets changed.** New pieces are added around what already works.

## 4. VMware networks (Virtual Network Editor)

| VMnet | Type | Subnet | VMware DHCP | Host adapter IP | Purpose |
|---|---|---|---|---|---|
| VMnet0 | Bridged | — | — | — | not used |
| VMnet1 ("LAN") | Host-only | 192.168.52.0/24 | off (FortiGate does DHCP) | 192.168.52.1 | Corporate LAN: AD, Windows, SIEMs |
| VMnet3 ("Kali") | Host-only | 192.168.245.0/24 | off | 192.168.245.254 | Kali behind FortiGate |
| VMnet4 | Host-only | 10.0.30.0/24 | **off** (pfSense does DHCP) | 10.0.30.5 static, **no gateway** | pfSense LAN, will be the DMZ |
| VMnet8 | NAT | 192.168.192.0/24 | on | 192.168.192.1 | "Internet". VMware NAT gateway is 192.168.192.2 |
| "Malware analysis" | Host-only | 192.168.232.0/24 | on | not connected (good) | Isolated malware VM |

## 5. VM inventory (current)

| VM | Role | IP(s) |
|---|---|---|
| FortiGate | Main firewall, trial license: 3 interfaces / 3 policies / 3 routes | WAN 192.168.192.136 · LAN (port2) 192.168.52.2 · Kali side 192.168.245.1 |
| pfSense CE 2.9 | DMZ firewall (new) | WAN em0 192.168.192.137 (DHCP from NAT) · LAN em1 10.0.30.1/24 |
| Windows Server 2022 PDC | AD DC + DNS | 192.168.52.20 |
| Windows Server 2022 ADC | Additional DC | 192.168.52.30 |
| Windows 11 | Workstation | 192.168.52.129 |
| Clone of Windows 11 | Workstation | 192.168.52.131 |
| Clone of Windows 11 (2) | Workstation | 192.168.52.130 |
| Ubuntu Server (Elastic) | SIEM, Fleet, Defend console | 192.168.52.139 · NAT 192.168.192.129 |
| Ubuntu Server (Wazuh) | Second SIEM (off unless comparing) | 192.168.52.132 · NAT 192.168.192.138 |
| Kali Linux | Attacker | eth0 192.168.245.10 · eth1 (VMnet8, DHCP) 192.168.192.x, route 10.0.30.0/24 via 192.168.192.137 |
| Windows 11 (Malware Analysis) | Malware lab, isolated | VMnet "Malware analysis" |
| Metasploitable2 | Vulnerable target, DMZ (VMnet4), pfSense static mapping | 10.0.30.20 ✅ |
| OWASP BWA | Vulnerable web apps, DMZ (VMnet4), pfSense static mapping | 10.0.30.10 ✅ |
| Sophos Firewall | Not used (see section 9) | — |
| Windows XP Professional | Off | — |
| GNS3 VM | Off, not needed | — |

### VMware NAT DHCP reservations (VMnet8)

The VMware DHCP range on VMnet8 is 192.168.192.128 – .254, with 30-minute leases, so IPs move unless they are reserved.
Reservations live in `C:\ProgramData\VMware\vmnetdhcp.conf`, under `# Virtual ethernet segment 8`, after `host VMnet8 {...}`.
Edit it as Administrator, then run `Restart-Service VMnetDHCP`.
Re-check the file after any Apply in Virtual Network Editor, because Apply may rewrite it.

| Host block | MAC | Fixed IP |
|---|---|---|
| elastic-nat | 00:0C:29:DA:4D:21 | 192.168.192.129 |
| wazuh-nat | 00:0C:29:63:52:59 | 192.168.192.138 |
| pfsense-wan | 00:0C:29:84:AD:BA | 192.168.192.137 (the Kali route depends on it) |
| kali-nat | 00:0C:29:9A:8C:3B | 192.168.192.140 (Kali eth1, attacker "from the Internet") |

### FortiGate DHCP on 192.168.52.0/24

| Setting | Value |
|---|---|
| Range | 192.168.52.128 – 192.168.52.254 |
| DNS | 192.168.52.20, 192.168.52.30 |
| Lease | 7 days |

- **Static IPs must stay outside .128–.254.** The planned new ones, .50 and .51, are outside.
- TODO: Elastic (.139) and Wazuh (.132) sit inside the range. Add DHCP reservations for them:
  FortiGate → `LAN` → `DHCP Server` → `Advanced` → `IP Address Assignment Rules`.

## 6. Target design (see `lab-target.drawio`)

| New item | Where | IP |
|---|---|---|
| pfSense as DMZ firewall | WAN on VMnet8, LAN on VMnet4 | 192.168.192.137 / 10.0.30.1 |
| OWASP BWA | DMZ (VMnet4), pfSense static DHCP mapping | 10.0.30.10 |
| Metasploitable2 | DMZ (VMnet4), pfSense static DHCP mapping | 10.0.30.20 |
| SENSOR (Ubuntu): Suricata, Zeek, Velociraptor server | VMnet1 mgmt + sniff NICs (no IP, promiscuous) on VMnet1 and VMnet4 | 192.168.52.50 |
| SOC-TOOLS (Ubuntu): DFIR-IRIS, MISP (Docker) | VMnet1 | 192.168.52.51 |
| Kali second NIC | VMnet8, so it attacks the DMZ "from the Internet" | DHCP |

### Logs into Elastic

- FortiGate syslog → 192.168.52.139 (as today).
- pfSense syslog → 192.168.192.129. That is the Elastic NAT NIC, which sits on the same network as the pfSense WAN.
- SENSOR → Elastic Agent → 192.168.52.139.

### RAM profiles (approx.)

| Profile | Running |
|---|---|
| Daily monitoring | FortiGate, PDC, 1 Win11, Elastic, SENSOR |
| Attack day | the above + Kali + DMZ targets |
| Case work | the above, with SOC-TOOLS instead of Kali |

## 7. pfSense configuration done

| Setting | Value |
|---|---|
| Install | Netgate Installer (needs Internet during install) |
| VM | 1 GB RAM, 1 vCPU, 16 GB disk, **UEFI firmware**, **UFS** filesystem |
| NICs | Adapter 1 = NAT → em0 WAN. Adapter 2 = Custom VMnet4 → em1 LAN |
| LAN | 10.0.30.1/24, DHCP pool 10.0.30.100 – 10.0.30.200 |
| Hostname / domain | pfsense / `corp.home.arpa` (not `.local`: pfSense warns it clashes with mDNS) |
| Timezone | Etc/UTC, NTP 2.pfsense.pool.ntp.org |
| WAN | DHCP, **Block RFC1918 unchecked** (WAN is on a private network), block bogons on |
| DNS servers | 1.1.1.1, 8.8.8.8 |
| DNS Resolver | Forwarding mode on |
| GUI | https://10.0.30.1. Default login changed in the wizard; password kept in a password manager only |
| Status | WAN and LAN up, gateway WAN_DHCP 192.168.192.2 online, Internet works |
| TODO | Take a snapshot named `clean-install` |

## 8. Problems hit and fixes

| Problem | Cause | Fix |
|---|---|---|
| Netgate Installer stuck on "WAN Network Mode Setup" | WAN NIC on host-only, so no Internet | Swap adapters: Adapter 1 = NAT |
| Boot: `Can't find /boot/zfsloader` | ZFS + BIOS boot fails on VMware | Firmware → UEFI (no Secure Boot), reinstall with UFS, disconnect ISO after install |
| pfSense LAN default 192.168.1.1 | Same subnet as the home router | LAN moved to 10.0.30.1/24 |
| pfSense on the same switch as AD | Adapter 2 was "Host-only" = VMnet1. Its DHCP would fight FortiGate DHCP | Adapter 2 → new VMnet4, VMware DHCP off on VMnet4 |
| No Internet from pfSense **or** host after setup | Host VMnet4 adapter took a default gateway 10.0.30.1 from pfSense DHCP, so host traffic looped into pfSense | Host VMnet4 static 10.0.30.5/24, no gateway, no DNS (`netsh ... static 10.0.30.5 255.255.255.0`) |
| DMZ VM kept the pool IP (.101) after adding a static mapping | Lease was handed out before the mapping existed | Delete the lease in Status > DHCP Leases, then `dhclient -r eth0 && dhclient eth0` (or reboot) |
| Kali → DMZ ping 100% loss | New WAN pass rule sat below a block rule (pfSense matches top-down, first match wins) | Move the pass rule above the block (drag, or the anchor icon), Save, Apply |
| AD domain field pre-filled with the ISP/router name | Came from the home router DHCP | Set to the reserved internal name corp.home.arpa |

## 9. Decisions and open points

- **FortiGate is kept.** Its trial allows only 3 interfaces, 3 policies and 3 routes, and all 3 interfaces are in use. That is why pfSense was added for the DMZ.
- **Why pfSense and not Sophos (for now):**
  - pfSense is light (1 GB) and needs no account or license.
  - It is already installed and working.
  - Sophos Firewall Home Edition is free and a full NGFW (IPS, web filter) with no interface limit. But it is heavier, needs a Sophos account and a license file, and has RAM caps.
  - Sophos and Fortinet are both common in Egyptian companies, so Sophos is worth adding later as an option.
- **Old AD domain is a real public company domain** (not owned by the user). It works, but:
  - The real site does not resolve inside the lab.
  - It looks bad in screenshots and posts.
  - It is not best practice.
  - Option for later: build a new AD as `corp.home.arpa`. Do not rename the old one.
- **Metasploitable2 and OWASP BWA** are useful for T1190 practice and Suricata/Zeek alerts, and they are light. But they are too old to run Elastic Agent, so they give network visibility only.
  Later: add a modern Ubuntu 24.04 DMZ server (DVWA or Juice Shop in Docker) with Elastic Agent.
- Malware VM stays isolated: no gateway, no host adapter.
- Host is connected to VMnet3 (Kali). Fine for training. Remove that host adapter before running real exploits.
- Elastic Defend: telemetry and prevention are free (Basic).
  - Response actions such as host isolation likely need a Platinum/Enterprise trial. Save the 30-day trial for when the lab is complete.
  - Velociraptor can quarantine hosts for free.

## 10. Progress

- [x] Tool and VM plan
- [x] pfSense installed and online
- [x] Current and target diagrams
- [x] FortiGate DHCP range checked (.50/.51 are free)
- [ ] pfSense snapshot `clean-install`
- [ ] DHCP reservations for Elastic and Wazuh on FortiGate
- [x] OWASP BWA on VMnet4 → 10.0.30.10 (pfSense static mapping)
- [x] Metasploitable2 on VMnet4 → 10.0.30.20 (pfSense static mapping)
- [x] Kali second NIC on VMnet8 + routed DMZ access (WAN pass rule 192.168.192.0/24 → 10.0.30.0/24, logged; route on Kali via 192.168.192.137). Ping to 10.0.30.10 works
- [x] Kali route persistent: `nmcli connection modify "Wired connection 2" +ipv4.routes "10.0.30.0/24 192.168.192.137"`
- [x] VMware NAT DHCP reservations: Elastic .129, Wazuh .138, pfSense WAN .137
- [ ] Snapshots: pfSense `dmz-ready`, Kali `dmz-route`
- [x] pfSense syslog → Elastic. Kibana: Fleet Server Policy + integration `pfsense-dmz-logs` (UDP, 0.0.0.0:9001, TZ offset UTC, preserve original). pfSense: Status > System Logs > Settings, format RFC 5424, remote 192.168.192.129:9001, Everything. Data lands in `logs-pfsense.log-default` (check with `data_stream.dataset : "pfsense.log"`). Kali eth1 seen as 192.168.192.140
- [ ] Reserve Kali eth1 at .140 in vmnetdhcp.conf (block written, apply + verify)
- [x] Kibana Advanced Settings `dateFormat:tz` = UTC
- [ ] pfSense syslog → Elastic
- [x] SENSOR VM: Ubuntu Server 24.04 LTS, 4 GB / 2 vCPU / 40 GB, no LVM, hostname `sensor`, mgmt NIC on VMnet1 192.168.52.50 static (GW 192.168.52.2, DNS 192.168.52.20), OpenSSH on
- [x] SENSOR: sniff NICs (no IP, promiscuous, NOARP, IPv6 off, offloads off) via `/etc/systemd/system/sniff@.service`, enabled for ens37 + ens38. ens33 = mgmt (VMnet1, 00:0c:29:65:78:b8) · ens37 = sniff VMnet1 (…:c2) · ens38 = sniff VMnet4 / DMZ (…:cc). Verified with tcpdump on ens38 (Kali → 10.0.30.10)
- [x] SENSOR DNS: 192.168.52.20 + 1.1.1.1 fallback (PDC is often off); cloud-init network config disabled
- [x] SENSOR: Suricata 8.0.8 (OISF PPA). Config edits:
  - HOME_NET = [192.168.52.0/24,10.0.30.0/24]
  - af-packet section only: ens37 + ens38 (cluster-id 98); the pcap/af-xdp/dpdk sections keep eth0 and are unused
  - community-id true (default in v8)
  - Backup at `/etc/suricata/suricata.yaml.orig`
  - Rules: `suricata-update` (ET Open, about 53.7k enabled). The engine needs about 1 min to load after a restart
  - First alert: sid 2009358 "ET SCAN Nmap Scripting Engine User-Agent", Kali 192.168.192.140 → 10.0.30.10:80
  - Gotcha: with Suricata 8, `/etc/suricata` needs sudo even to read; use perl, scoped to the af-packet section, because a plain sed changes every `- interface: eth0` in the file
- [ ] SENSOR: `apt full-upgrade` (about 226 packages pending)
- [x] SENSOR: Elastic Agent 9.5.7, **x86_64** build (not arm64), enrolled to https://192.168.52.139:8220 with `--insecure`, because Fleet Server uses a self-signed cert. Policy "Sensor Policy" = System + Suricata integration (/var/log/suricata/eve.json)
- [x] Suricata alerts in Kibana: `data_stream.dataset : "suricata.eve" and event.kind : "alert"`. The alert from sid 2009358 arrived with ECS fields (rule.name, source/destination, url, user_agent, network.community_id; in_iface ens38)
  - `_ignored` on some `suricata.eve.*` fields (direction, flow.*, *_progress) = new Suricata 8 fields the integration does not map yet. Harmless
  - Correlation tip: pfSense filterlog and Suricata both carry `network.community_id`. Search one community ID to see the firewall decision and the IDS alert for the same flow
- [ ] Optional: enable the prebuilt Elastic Security rule for external alerts so Suricata alerts show up in Security → Alerts
- [ ] Later: replace `--insecure` with `--certificate-authorities=<Fleet CA>` on all agents
- [x] SENSOR: Zeek 9.0.2 (`zeek-lts` from the OBS repo `security:zeek` xUbuntu_24.04, installed in /opt/zeek)
  - `node.cfg` cluster: logger-1, manager, proxy-1, worker-ens37, worker-ens38. Backup at `node.cfg.orig`
  - `networks.cfg`: 192.168.52.0/24 Corporate LAN, 10.0.30.0/24 DMZ
  - `local.zeek` + `policy/tuning/json-logs.zeek` + `policy/protocols/conn/community-id-logging`
  - `zeekctl deploy`; cron `*/5 * * * * /opt/zeek/bin/zeekctl cron` (the minimized Ubuntu needed `apt install cron`)
  - Logs: /opt/zeek/logs/current/*.log (JSON). `community_id` is in conn.log only
  - Verified: Kali curl → http.log + conn.log entries; ens37 also sees the SENSOR's own apt traffic on VMnet1
- [x] Kibana: Zeek integration `zeek-sensor` on Sensor Policy (base path /opt/zeek/logs/current). Verified: `data_stream.dataset : "zeek.http" and source.ip : "192.168.192.140"`. The pipeline also adds `network.community_id` to http events
  - **Start order matters:** start Elastic first and wait for Kibana, then the other VMs. If an agent shows Offline with "no route to host" (it booted before Elastic), run `sudo systemctl restart elastic-agent`. Retry backoff otherwise grows to 10 min
- [x] Elastic Defend `defend-windows-endpoints` (Traditional Endpoints, Complete EDR) added to **Windows Policy**. PC-01 (agent 9.5.1): ElasticEndpoint service running, Windows Security Center shows Elastic Security as AV (Microsoft Defender goes passive)
- [x] Defend test with EICAR (written by PowerShell into Downloads) → "Malware Prevention Alert" (High, risk 73). File quarantined to `C:\.equarantine\`. The alert shows the process chain WindowsTerminal.exe → powershell.exe → eicar.com, user, host and SHA256
- [x] Prebuilt Elastic rules: installed all (2283 Elastic + 5 custom DEPI). Enabled High + Critical from tags `OS: Windows` + `Data Source: Elastic Defend` (505 matched), plus External Alerts → **127 enabled**. Slowest query ~430 ms on the 8 GB Elastic VM; all Succeeded
  - Disable: "Machine Learning Detected a Suspicious Windows Event..." (needs ML / Platinum) and "Deprecated - SUNBURST..."
  - Do **not** run "Fill gaps": the ~5 months of unfilled gaps come from the lab being powered off; filling would replay all rules over that history
  - Kibana shows UTC (`dateFormat:tz`); local Egypt time = UTC+2
- [x] External Alerts works: Kali curl with Nmap UA → "Web Application Attack" alert in Security > Alerts. The rule runs every 1 min, query `event.kind:alert and not event.module:(endgame or endpoint or cloud_defend)`, and the alert name comes from the event `message` (rule name override)
  - Tuning: "Generic Protocol Command Decode" (SURICATA HTTP decoder rule) fired on the host browser ↔ Kibana traffic. Rule exception `Kibana UI traffic - Suricata HTTP decoder noise` on External Alerts: `rule.name` is `SURICATA HTTP Response excessive header repetition` AND `source.ip 192.168.52.139` AND `source.port 5601`
- [x] First attack simulation on PC-01 (Atomic Red Team). Installed via `install-atomicredteam.ps1` + `Install-AtomicRedTeam -getAtomics` (needed TLS 1.2 + `Install-Module powershell-yaml`; PDC had to be up for DNS). Ran T1003.001 at 11:03 local / 09:02 UTC
  - Elastic Defend **prevented** every prereq payload (BadPotato.exe, SOAPHound.exe, AdFind.exe, excelxll_*.xll, …) → 25 "Malware Prevention Alert" (High) on pc-01, all result=success. LSASS rule never fired because the payloads were blocked before the dump step
  - Triage practice: grouped alerts by `process.parent.name` → one WindowsTerminal.exe→powershell.exe story + the Suricata External Alerts group. Analyze event showed the full process tree, file path and SHA256. Enriched `excelxll_x86.xll` hash on VirusTotal = 46/71 malicious (trojan.leonem). Verdict: True Positive / benign (authorized test). Closed with note
  - Cleanup after testing: `Remove-Item C:\AtomicRedTeam\tmp -Recurse -Force` (payloads are real malware)
- [x] Second attack on PC-01 (Atomic Red Team T1548.002-1, UAC bypass via Event Viewer / `mscfile` hijack). Defend did **not** block it (benign LOLBIN `eventvwr.exe` + registry edit) — exit 0, telemetry captured in `endpoint.events.registry` + Sysmon (`reg.exe` writes `...\mscfile\shell\open\command` = `C:\Windows\System32\cmd.exe`)
  - **Detection gap found:** the prebuilt rule "Bypass UAC via Event Viewer" (High) is enabled but did **not** alert across 3 runs. Its registry pattern expects `...\Software\Classes\mscfile\...` while Defend records the per-user class hive as `...\<SID>_Classes\mscfile\...`. Idea for later: write a custom KQL rule `registry.path : "*mscfile*shell*open*command*" and registry.data.strings : "*cmd.exe*"` on `logs-endpoint.events.registry-*`, High / risk 73, MITRE T1548.002
  - New PowerShell window needs `Set-ExecutionPolicy -Scope Process Bypass -Force` + re-`Import-Module ...Invoke-AtomicRedTeam.psd1` before `Invoke-AtomicTest`. Cleanup leaves a registry key: `Invoke-AtomicTest T1548.002 -TestNumbers 1 -Cleanup`
- [x] Zeek alert-noise tuning: `zeek.notice` `SSL::Invalid_Server_Cert` was flooding External Alerts (Zeek has no local CA store, so every TLS cert to Microsoft/Azure telemetry fails validation — benign; `event.kind:alert` so External Alerts swept them all). Fix at source: `redef Notice::ignored_types += { SSL::Invalid_Server_Cert };` appended to `local.zeek` (no editor: `sudo tee -a`), then `zeekctl deploy`. Open alerts dropped **124 → 46**; closed the old ones with filter `zeek.notice.note : "SSL::Invalid_Server_Cert"`. (Prod fix would be to repair Zeek's CA store, not ignore the notice — it can be a real MITM/self-signed-C2 signal)
- [x] Elastic Defend rollout beyond PC-01 (agents were already enrolled, just powered off — no re-enroll/token needed): **PC-02** on Windows Policy = Complete EDR (prevention, registers as AV); **PDC + ADC** on Windows Server Policy = **Data Collection** mode (detection/telemetry only, no prevention). Added via policy (Add integration → Elastic Defend → Data Collection), auto-deploys on check-in. Data Collection never registers as AV and leaves Microsoft Defender active — verify on a DC with `Get-Service ElasticEndpoint` (Running), not Windows Security. **Design rule: prevention on workstations, detection on domain controllers** (prevention on a DC could block a legit AD operation)
- [ ] Next attack ideas: write the custom UAC rule above and re-run T1548.002-1 to watch it fire (prove the gap → fill it); then try a benign-binary LOLBAS test for the prebuilt query rules  ← **next**
- [ ] Later: upgrade the Fleet Server agent (9.5.0) first, then the other agents (PC-01 9.5.1, sensor 9.5.7)
- [ ] Next options: prebuilt network rules / external alerts in Security · Velociraptor · SOC-TOOLS
- [x] Velociraptor DFIR server on the SENSOR (0.77.4, single Go binary). GitHub ships the Linux binary gzipped (`...-linux-amd64.gz` → `gunzip`). `config generate -i`: Self Signed SSL, 10-year PKI, **public hostname = the sensor `192.168.52.50`** (not a client IP), frontend `0.0.0.0:8000`, GUI `0.0.0.0:8889` (edit the GUI `bind_address` from `127.0.0.1`), datastore `/opt/velociraptor`. Client config: `velociraptor --config server.config.yaml config client > client.config.yaml`. Runs as systemd `velociraptor_server`. GUI at `https://192.168.52.50:8889`
- [x] First Velociraptor client: PC-01. Windows binary is only offered gzipped (`...-windows-amd64.exe.gz`) or as `.msi` — **no bare `.exe`** (the plain `.exe` URL 404s, which looked like a firewall block). FortiGate also throttled the big GitHub download on PC-01; fetched on the host and moved it over. Install: `velociraptor.exe --config client.config.yaml service install`. Client appeared in the GUI, ran `Windows.System.Pslist` (133 processes with SHA256 + signature trust) — remote forensics working
- [x] First Velociraptor hunt — wrote a custom VQL artifact `Custom.Windows.UACBypass.Mscfile` (`velociraptor/Custom.Windows.UACBypass.Mscfile.yaml`) that globs `HKEY_USERS\*\...\mscfile\shell\open\command` for a suspicious value. Proved the full **attack → hunt → find** loop on PC-01: 0 rows on the clean host, then planted the key (`reg add ...mscfile\shell\open\command /ve /d C:\Windows\System32\cmd.exe`) → 2 rows returned (`cmd.exe`, in both the `\Software\Classes\` and `_Classes` hive views). This is the custom detection that fills the prebuilt-rule gap found earlier. Cleanup: `reg delete "HKCU\Software\Classes\mscfile" /f`
- [x] Velociraptor client deployed to PC-02 and PDC (distributed from the sensor over the LAN to avoid the GitHub/FortiGate download issue: `scp` the exe + `client.config.yaml` from the sensor, then `service install`). [ ] ADC still pending (same 3 commands); then run the UAC-bypass hunt across all hosts at once
- [x] Elastic Defend on PC-02 + PDC + ADC (above). Remaining: PC-03 / any other Win11 — just power them on, they auto-install from their policy
- [ ] SOC-TOOLS: DFIR-IRIS + MISP (+ link to Shuffle)
- [ ] SOAR / automation with `n8n` (self-hosted): build playbooks on real lab data, e.g. Elastic alert (webhook) → VirusTotal hash enrichment → open DFIR-IRIS case + notify → Velociraptor host isolation → log IOC in MISP
- [x] FortiGate **FSSO** (Fortinet Single Sign-On), **Agentless polling** mode — IP ↔ AD username now working (FortiOS v8.0). Result: FortiView → Sources shows `basel → 192.168.52.129 (PC-01)` instead of a bare IP. Setup notes / gotchas:
  - `Security Fabric → External Connectors → Poll Active Directory Server`, pointing at the PDC (`192.168.52.20`), bound with a Domain Admin account.
  - It needs an **LDAP Server** object first. The GUI only offered STARTTLS/LDAPS, which **failed** because the DC has no certificate (no AD CS in the lab). Fix: create the LDAP server, then switch it to plain LDAP in the CLI — `config user ldap / edit <name> / set secure disable / set port 389`. Verify with `diagnose test authserver ldap <name> <user> <pass>` → `succeeded!`. Bind user works best as a **UPN** (`user@domain`).
  - The poll connector came up **red/Down** at first: agentless polling reads the DC event logs over **WMI/DCOM**, blocked by the DC's Windows Firewall. Fix on the DC: `Enable-NetFirewallRule -DisplayGroup "Windows Management Instrumentation (WMI)"` → connector went green.
  - FSSO learns a user on a **new interactive logon** (events 4768/4624); machines with no fresh domain logon show only an IP until someone logs on.
  - [ ] Tomorrow: make it actionable — create an **FSSO user group** and use it in a **firewall policy** (allow/deny by user, not IP). Also add the ADC as a second poll server.
- [ ] Atomic Red Team / Caldera scenarios (AD attacks: Kerberoasting, AS-REP, DCSync, PtH, BloodHound)
- [ ] Optional: new AD `corp.home.arpa`, Sophos Home, modern DMZ web server

## 11. How to resume in a new chat

Tell Claude: "read `07-home-lab/README.md` and continue from the next unchecked step".
