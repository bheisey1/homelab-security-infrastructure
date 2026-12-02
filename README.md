

# 🛡️ Enterprise Home Lab & Network Security Infrastructure

A multi-OS home lab and perimeter security environment built on repurposed enterprise hardware to practice **Systems Administration**, **Data Center / Infrastructure Operations**, **Network Engineering**, and **Defensive/Offensive Security Operations** aligned with **CompTIA Security+ (SY0-701)** and **Network+ (N10-009)** objectives.

---

## 🏗️ Network & Lab Architecture

```text
                        [ ISP Cable Modem / Gateway ]
                                      │
                        (WAN — DHCP / Bridge Mode)
                                      │
                                      ▼
                ┌──────────────────────────────────────────┐
                │   ThinkPad T450 Perimeter Firewall       │
                │   • OS: OPNsense (FreeBSD / PF Engine)   │
                │   • NICs: USB 3.0 GbE (WAN) + Intel (LAN)│
                │   • Security: Suricata IDS/IPS, ACLs,    │
                │     Unbound DNS Blocklists, WireGuard    │
                └─────────────────────┬────────────────────┘
                                      │
                        (LAN — 192.168.1.0/24)
                                      │
              ┌───────────────────────┼───────────────────────┐
              ▼                       ▼                       ▼
┌──────────────────────────┐ ┌─────────────────┐ ┌─────────────────────────┐
│ Ubuntu Server (hpserver) │ │ Wi-Fi 6 AP Mode │ │ Admin & Lab Endpoints   │
│ • 2.0 TB SSD | 16 GB RAM │ │ • WPA3 Security │ │ • ThinkPad T490 (Linux) │
│ • Cockpit Web Admin      │ │ • Isolated IoT  │ │ • ThinkPad T14 Gen 1    │
│ • Samba SMB File Shares  │ │   & Trusted LAN │ │ • ThinkPad T480s (Win11)│
│ • Unattended-Upgrades    │ └─────────────────┘ └─────────────────────────┘
│ • Docker & Kasm Engine   │
└─────────────┬────────────┘
              │
              ▼
┌──────────────────────────────────────────────────────────────────────────┐
│ Ephemeral Kasm Workspaces Containers (Isolated Browser-Streamed Labs)    │
│ • Kali Linux (Recon & Enumeration)    • Forensic OSINT (Web Capture/Hash)│
│ • Fedora 41 (SELinux & firewalld)     • Ubuntu 24.04 LTS (AppArmor/UFW)  │
└──────────────────────────────────────────────────────────────────────────┘
```

---

## 🔧 Core Lab Projects & Capabilities

### 1. Linux Server Administration & Patch Automation (`Ubuntu Server` + `Kasm Workspaces`)
* **Hardware & Base OS:** Deployed headless **Ubuntu Server (`26.10`)** (`2.0 TB SSD`, `16 GB RAM`) managed via **SSH** (key-based authentication) and **Cockpit** (`:9090`), with **Samba (`SMB`)** configured for cross-platform network storage and **Rescuezilla** for bare-metal disk imaging.
* **Automated Patch Management & Lifecycle Maintenance (`unattended-upgrades`):**
  * Configured `unattended-upgrades` to automatically apply daily security patches, purge unused dependencies, and execute scheduled kernel-update reboots during a `3:00 AM` off-peak maintenance window.
  * Validated automation execution via dry-run testing (`unattended-upgrades --dry-run --debug`) and documented sequential interim-to-LTS release upgrade pathways (`do-release-upgrade` / `Prompt=normal`) to maintain continuous security support.
* **Ephemeral Lab Environments (`Docker` & `Kasm Workspaces`):** Provisioned disposable, browser-streamed security containers on demand:
  * **Kali Linux:** Network enumeration (`Nmap`), password auditing (`John the Ripper`), and packet inspection (`Wireshark`).
  * **Forensic OSINT:** Sandboxed passive reconnaissance (`WHOIS`, DNS enumeration) and tamper-evident web evidence capture (`SHA-256` hashing).
  * **Fedora 41 & Ubuntu 24.04 LTS:** Cross-distro Linux hardening comparing **SELinux** vs. **AppArmor** Mandatory Access Control (`MAC`) and `firewalld` vs. `UFW`.

### 2. Perimeter Firewall & Intrusion Prevention (`OPNsense`)
* **Hardware:** Repurposed Lenovo ThinkPad T450 (`Core i5-5300U` w/ AES-NI, `8 GB RAM`, `240 GB SSD`) configured as a headless, lid-closed network appliance.
* **Configuration & Hardening:**
  * Configured dual-interface routing (`WAN` via USB 3.0 Gigabit Ethernet + `LAN` via built-in Intel `I218-LM`), `NAT`, `DHCP` static reservations, and stateful top-down `ACL` rules.
  * Enabled **Suricata IDS/IPS** (Emerging Threats rulesets) and **Unbound DNS** malware/phishing blocklists to inspect and filter traffic at the network edge.
  * Implemented **WireGuard VPN** for encrypted remote administrative access.

### 3. Vulnerability Management & Media Sanitization (`NIST SP 800-88`)
* **Endpoint Auditing:** Performed offline vulnerability and patch gap assessments on end-of-life Windows 10 installations using `systeminfo`, **WES-NG** (CVE/CVSS mapping), and **WinPEAS** before decommissioning.
* **Hardware Break/Fix & Sanitization:** Standardized pre-deployment workflows across Lenovo ThinkPad T-series and HP systems (`DIMM RAM` and `NVMe/SATA/SAS` drive upgrades), verifying BIOS/UEFI security (`Computrace` disabled, `UEFI Secure Boot`), running hardware diagnostics, and executing **ATA Secure Erase** / full-disk zero-fills prior to OS provisioning.

---

## 🛠️ Troubleshooting & Lessons Learned
* **Resolving `systemd-networkd-wait-online` Boot Delays:** Diagnosed a degraded systemd health alert in Cockpit caused by an unplugged secondary NIC timing out during boot; disabled the unnecessary wait unit (`systemctl disable systemd-networkd-wait-online.service`) and cleared failed service states (`systemctl reset-failed`).
* **Handling Double-NAT & Bridge Mode Transitions:** Designed a two-stage firewall rollout (`Stage 1` isolated lab subnet behind ISP gateway → `Stage 2` full ISP Bridge Mode + standalone Wi-Fi 6 Access Point) to maintain household uptime while testing firewall rules.
* **Enforcing Media Sanitization on Acquired Hardware:** Verified the prevalence of residual data (`data remanence`) on secondary-market drives and instituted mandatory pre-use `ATA Secure Erase` procedures.

---

## 🎯 Target Certifications & Frameworks
* **CompTIA Security+ (`SY0-701`)** — *In Progress*
* **CompTIA Network+ (`N10-009`)** — *In Progress*

---

## 5. Self-Hosted CompTIA Security+ (`SY0-701`) Study & Slide Search PWA (`FastAPI` + `SQLite FTS5`)
* **Full-Stack Progressive Web App (`Port 8001`):** Built and deployed a mobile-first `FastAPI` and `SQLite` study PWA (`secplus-pwa.service` via `systemd`) with persistent database storage mounted on `/mnt/4tb/secplus-data`.
* **Adaptive Weak-Spot Drilling:** Tracks per-question attempt and miss ratios across all 5 `SY0-701` exam domains (`68+` practice questions) to dynamically prioritize missed topics.
* **Sub-50ms Full-Text PDF Slide Search (`SQLite FTS5`):** Indexed `902` pages of `CompTIA Security+ (SY0-701)` study handouts into a virtual `FTS5` search table with an interactive full-slide reader (`Prev / Next Page` navigation).

## 6. Linux Shell Automation & Scheduled Monitoring (`Bash` + `Cron`)
* **Automated Storage Threshold Monitoring (`scripts/disk-check.sh`):** Created an executable Bash health-check script (`df` + `awk`) to monitor `/mnt/4tb` capacity, trigger an `80%` utilization alert, and write timestamped entries (`$(date)`).
* **Scheduled Background Execution (`Cron`):** Configured `crontab` (`0 3 * * 6`) to run weekly capacity audits every Saturday at 3:00 AM without waking idle hard drive platters (`hd-idle`).
