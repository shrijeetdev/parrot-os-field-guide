# Parrot OS Field Guide

A practical, no-nonsense setup, hardening, and workflow reference for security practitioners, students, and penetration testers running Parrot Security OS.

![License: CC BY 4.0](https://img.shields.io/badge/License-CC_BY_4.0-lightgrey.svg?style=flat-square)
![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat-square)
![OS: Parrot Security](https://img.shields.io/badge/OS-Parrot_Security-00E5FF.svg?style=flat-square)

> **Legal and ethical use**
>
> Only test systems, networks, and applications that you own or have explicit, written authorization to assess. Unauthorized scanning, interception, or access attempts are illegal and carry severe criminal and civil penalties. Use this guide responsibly on isolated home labs, personal virtual machines, or legal training platforms such as Hack The Box, TryHackMe, and OverTheWire.

## Table of Contents

- [1. Parrot Security vs Parrot Home vs Kali Linux](#1-parrot-security-vs-parrot-home-vs-kali-linux)
- [2. Installation Options](#2-installation-options)
- [3. First 30 Minutes After Install](#3-first-30-minutes-after-install)
- [4. Hardening Your Attack Box](#4-hardening-your-attack-box)
- [5. Workflow Cheat Sheets](#5-workflow-cheat-sheets)
- [6. Organising Engagements](#6-organising-engagements)
- [7. Troubleshooting Common Parrot Issues](#7-troubleshooting-common-parrot-issues)
- [8. Learning Path: Zero to Junior Pentester](#8-learning-path-zero-to-junior-pentester)
- [9. Free Tools by the Author](#9-free-tools-by-the-author)
- [10. Contributing and License](#10-contributing-and-license)

---

## 1. Parrot Security vs Parrot Home vs Kali Linux

Choosing between Parrot editions and Kali comes down to whether you want a dedicated single-purpose attack VM or a Debian-based system that can also handle daily office, development, and privacy tasks comfortably.

| Feature | Parrot Security Edition | Parrot Home Edition | Kali Linux |
| :--- | :--- | :--- | :--- |
| **Base Distribution** | Debian Testing / Stable track | Debian Testing / Stable track | Debian Testing |
| **Default Desktop** | MATE (lightweight, fast) | MATE (lightweight, fast) | Xfce (GNOME/KDE available) |
| **Pre-installed Tools** | Full offensive security, forensics, and reversing suite | Daily driver apps, privacy tools (no pentest bloat) | Comprehensive offensive security suite |
| **Privacy & Anonymity** | AnonSurf, Tor, I2P, OnionShare included | AnonSurf, Tor, I2P, OnionShare included | Not pre-configured out of the box |
| **Default User Model** | Standard non-root user (`sudo` required) | Standard non-root user (`sudo` required) | Standard non-root user (`sudo` required) |
| **Resource Footprint** | Low RAM/CPU overhead; runs smoothly on 4 GB RAM | Very light; suitable for older laptops | Moderate; very stable under heavy VM loads |
| **Best Use Case** | Daily-driver laptop + pentesting, CTF labs, privacy | Developers, privacy-focused users, custom tool builds | Dedicated disposable assessment VMs, industry standard |

---

## 2. Installation Options

### VirtualBox / VMware (Recommended for Beginners & Client Isolation)
Running Parrot inside a hypervisor lets you take clean snapshots before risky tool installs or client engagements and keeps offensive traffic isolated from your host OS.
- **Tips:** Allocate at least **4 GB RAM** (8 GB recommended for Burp Suite + browser + Recon tools), **2–4 CPU cores**, and **60 GB+ dynamically allocated disk space**. Install guest additions (`virtualbox-guest-x11` or `open-vm-tools-desktop`) if clipboard sharing or screen resizing does not work out of the box. Use **NAT** for general browsing and **Bridged** or **Host-Only** networking when interacting with local lab VMs.

### Bare Metal
Installing directly on hardware gives full access to Wi-Fi chipsets (crucial for monitor mode and packet injection), GPU acceleration for hash cracking, and maximum disk I/O.
- **Tips:** Always select **Encrypted LVM (LUKS)** during the installer partitioning step so client reports, SSH keys, and captures remain protected if your laptop is lost or stolen.

### Dual Boot
Useful if you rely on Windows or macOS for corporate software but need native Linux hardware access for wireless or hardware testing.
- **Tips:** Shrink your existing partition from within your primary OS first rather than using the Linux installer's resizer. Disable **Fast Startup** and **BitLocker** (or suspend BitLocker) in Windows before resizing, and keep UEFI/Legacy boot modes consistent across both OS installs.

### Raspberry Pi / ARM
Parrot provides ARM builds suitable for lightweight drop-boxes, remote jump hosts, or portable wireless auditing rigs.
- **Tips:** Use a high-endurance A2 microSD card (minimum 32 GB) or boot from an external USB SSD for much better I/O reliability. Change default credentials immediately and disable password-based SSH authentication in favor of Ed25519 keys.

### Windows Subsystem for Linux (WSL)
Parrot can run under WSL2 on Windows for quick access to CLI utilities like `nmap`, `ffuf`, Python scripts, and SSH.
- **Tips:** Treat WSL as a command-line helper rather than a full pentest workstation. Raw sockets, Wi-Fi monitor mode, certain low-level `nmap` scan types, and GUI tools require extra configuration or simply work better in a full VirtualBox/VMware guest.

---

## 3. First 30 Minutes After Install

### 1. Update Safely with `parrot-upgrade`
Parrot uses a custom wrapper script to handle Debian dependency transitions cleanly. Avoid running `apt dist-upgrade` blindly when `parrot-upgrade` is available.

~~~bash
sudo apt update && sudo parrot-upgrade
~~~

If you only want to install a specific package without upgrading the entire OS:

~~~bash
sudo apt update && sudo apt install -y <package-name>
~~~

### 2. Verify Users and `sudo` Privileges
Parrot creates a non-root user during setup. Confirm your user belongs to the `sudo` group and avoid logging into the desktop as `root`.

~~~bash
whoami
groups
~~~

### 3. Disk Encryption Check
If you installed on bare metal or a portable drive, verify whether your root partition is backed by LUKS encryption:

~~~bash
lsblk -f
~~~

Look for `crypto_LUKS` on your primary partition. If you skipped full-disk encryption during install, use encrypted containers (such as VeraCrypt or `gocryptfs`) for all sensitive engagement files.

### 4. Enable Basic Firewall Rules
Parrot does not block outbound traffic, and most inbound ports are closed by default, but enabling `ufw` ensures accidental listeners are blocked from the network.

~~~bash
sudo apt install -y ufw
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw enable
sudo ufw status verbose
~~~

### 5. Take a Baseline Snapshot (VMs)
If you are inside VirtualBox or VMware, shut down the VM cleanly right after updating and take a snapshot named **`01-clean-updated-baseline`**. Whenever a tool breaks Python dependencies or an engagement ends, you can revert in seconds.

### 6. Set Up Useful Shell Aliases (`~/.bashrc`)
Add practical shortcuts to reduce repetitive typing during engagements:

~~~bash
cat << 'EOF' >> ~/.bashrc

# Pentest & workflow helpers
alias ll='ls -alFh'
alias myip='curl -s https://ifconfig.me && echo ""'
alias serve='python3 -m http.server 8000'
alias ports='ss -tulnp'
EOF
source ~/.bashrc
~~~

---

## 4. Hardening Your Attack Box

An attack box holds sensitive reconnaissance data, credentials, SSH keys, and client vulnerability details—making it a high-value target itself.

- **Verify No Services Are Listening by Default:** Check open sockets before connecting to untrusted networks or assessment VPNs.
  ~~~bash
  sudo ss -tulnp
  ~~~
  Ensure SSH (`sshd`), Apache, or database services are stopped unless actively required (`sudo systemctl disable --now ssh`).
- **Firewall Hygiene (`ufw`):** Keep incoming connections denied by default. When you intentionally host a payload or reverse shell listener on a lab network, open only that specific port temporarily and delete the rule afterward (`sudo ufw delete allow 4444/tcp`).
- **AnonSurf Explained Honestly:** Parrot includes **AnonSurf**, which routes system-wide TCP traffic and DNS queries through the Tor network using `iptables`.
  - *What it is good for:* Hiding your source IP during passive OSINT browsing or accessing `.onion` resources without configuring individual apps.
  - *Its limits:* Tor does not carry raw UDP traffic or ICMP (`ping`), which breaks most `nmap` scans, traceroutes, and reverse shells. Exit nodes are noisy, heavily rate-limited by WAFs/CDNs, and strictly unsuitable for authorized client penetration tests where your source IP must be allowlisted and accountable.
  ~~~bash
  sudo anonsurf start
  sudo anonsurf status
  sudo anonsurf stop
  ~~~
- **Browser Profile Separation:** Never mix personal logins (email, banking, GitHub) with testing traffic. Create dedicated Firefox profiles (`firefox -P`)—for example, `default-personal` and `pentest-burp`—so untrusted target JavaScript, malicious cookies, or proxy certificates never touch your personal sessions.
- **Password Manager:** Use an offline-capable password manager like **KeePassXC** (installed via `sudo apt install keepassxc`) to store lab credentials, API tokens, and engagement passphrases in an encrypted `.kdbx` database.
- **Keep Client Data Encrypted:** Store active client scopes, evidence, and reports inside an encrypted volume or directory, and securely wipe temporary files after final delivery and retention windows expire.
- **VPN for Client Work:** Always connect to client environments or lab networks (HTB/THM) over the provided OpenVPN or WireGuard tunnel, verify routing with `ip route`, and confirm your tunnel interface (`tun0` or `wg0`) before launching any scans.

---

## 5. Workflow Cheat Sheets

All examples below use safe documentation placeholders (`10.10.10.10`, `example.com`, and `scanme.nmap.org`, which the Nmap project explicitly permits for light testing).

### Recon and Enumeration

**1. Fast TCP Top-Ports Discovery + Service/Script Enumeration**
~~~bash
nmap -sC -sV -T4 -oA scans/nmap-initial scanme.nmap.org
~~~
*What this tells you:* Identifies open top-1,000 TCP ports, probes service versions (`-sV`), runs safe default NSE scripts (`-sC`), and saves results in normal, XML, and grepable formats (`-oA`).

**2. Full TCP Port Sweep (All 65,535 Ports)**
~~~bash
nmap -p- --min-rate 1000 -T4 -oN scans/nmap-allports 10.10.10.10
~~~
*What this tells you:* Finds non-standard high ports (such as administrative panels or custom APIs on ports 8080, 8443, or 9000+) that default scans miss.

**3. Web Technology Fingerprinting**
~~~bash
whatweb -v http://example.com
~~~
*What this tells you:* Reveals web server software, backend frameworks, CMS versions, cookies, and HTTP security headers at a glance.

**4. Directory and Content Discovery (`ffuf` or `gobuster`)**
~~~bash
ffuf -u http://example.com/FUZZ -w /usr/share/wordlists/dirb/common.txt -mc 200,204,301,302,307,401,403
~~~
~~~bash
gobuster dir -u http://example.com -w /usr/share/wordlists/dirb/common.txt -x php,html,txt,bak
~~~
*What this tells you:* Discovers hidden directories, backup files, and unlinked endpoints returning valid or restricted HTTP status codes.

---

### Web Testing Setup (Burp Suite + Firefox)

1. Launch **Burp Suite** from the Parrot menu (`Pentesting -> Web Application Analysis -> burpsuite`) and verify the proxy listener is active on **`127.0.0.1:8080`** under **Proxy -> Proxy settings**.
2. Open your dedicated testing Firefox profile (`firefox -P`) and configure manual proxy settings (or use the **FoxyProxy** browser extension) to send HTTP and HTTPS traffic to `127.0.0.1` port `8080`.
3. With Burp running, browse to **`http://burpsuite`** (or `http://127.0.0.1:8080`), download **CA Certificate** (`cacert.der`), then import it in Firefox under **Settings -> Privacy & Security -> Certificates -> View Certificates -> Authorities -> Import** (check *Trust this CA to identify websites*).

*What this tells you:* Allows you to intercept, inspect, modify, and replay encrypted HTTPS requests and responses between your browser and the target web application.

---

### Traffic Analysis (`tcpdump` & Wireshark)

**1. Capture Packets on a Specific Interface to a `.pcap` File**
~~~bash
sudo tcpdump -i eth0 host 10.10.10.10 -w captures/target-traffic.pcap
~~~
*What this tells you:* Records full raw packets to and from `10.10.10.10` without truncation so you can inspect payloads offline in Wireshark.

**2. Live Cleartext HTTP / DNS Inspection on the CLI**
~~~bash
sudo tcpdump -i eth0 -n -A 'port 80 or port 53'
~~~
*What this tells you:* Displays DNS lookups and unencrypted HTTP headers/bodies in real time in your terminal.

**3. Essential Wireshark Display Filters**
~~~text
ip.addr == 10.10.10.10 && tcp.port == 80
http.request.method == "POST"
dns.qry.name contains "example.com"
tcp.flags.syn == 1 && tcp.flags.ack == 0
~~~
*What this tells you:* Isolates specific conversations, form submissions, DNS queries, or outbound connection attempts inside large packet captures.

---

### Password Auditing Concepts (On Your Own Hashes)

Always test password strength only against hashes generated from your own lab accounts or authorized audit dumps. Parrot includes wordlists under `/usr/share/wordlists/` (decompress `rockyou.txt.gz` first if needed using `sudo gzip -d /usr/share/wordlists/rockyou.txt.gz`).

**1. Benchmark Supported Hash Modes**
~~~bash
hashcat -b -m 0
~~~
*What this tells you:* Measures your CPU/GPU cracking speed for raw MD5 (`-m 0`) and confirms OpenCL/CUDA drivers are working properly.

**2. Dictionary Attack Against Sample Hashes (`hashcat`)**
~~~bash
# Mode 0 = MD5 | Mode 1000 = NTLM | Mode 1800 = sha512crypt (Linux /etc/shadow) | Mode 3200 = bcrypt
hashcat -m 1000 -a 0 hashes.txt /usr/share/wordlists/rockyou.txt -o cracked.txt
~~~
*What this tells you:* Tests candidate passwords from a wordlist against target hashes using straight dictionary mode (`-a 0`) and writes recovered pairs to `cracked.txt`.

**3. Rule-Based Mangling for Realistic Password Patterns**
~~~bash
hashcat -m 1000 -a 0 hashes.txt /usr/share/wordlists/rockyou.txt -r /usr/share/hashcat/rules/best64.rule
~~~
*What this tells you:* Applies common human transformations (capitalizing first letters, appending years or symbols) to base dictionary words.

---

### Wireless Auditing Concepts (On Your Own Network)

Requires a compatible external USB Wi-Fi adapter supporting monitor mode and packet injection. Test strictly against your own home router/AP.

**1. Check Wireless Interface & Enable Monitor Mode**
~~~bash
iwconfig
sudo airmon-ng check kill
sudo airmon-ng start wlan0
~~~
*What this tells you:* Stops interfering network managers and creates a monitor-mode interface (typically `wlan0mon`) capable of capturing raw 802.11 management and data frames.

**2. Survey Nearby Access Points and Connected Clients**
~~~bash
sudo airodump-ng wlan0mon
~~~
*What this tells you:* Lists broadcasting SSIDs, BSSIDs (MAC addresses), channels, encryption types (WPA2/WPA3), signal strength, and associated client stations.

**3. Capture a WPA2 Four-Way Handshake on Your Own AP**
~~~bash
sudo airodump-ng -c 6 --bssid AA:BB:CC:DD:EE:FF -w captures/home-ap wlan0mon
~~~
*What this tells you:* Locks onto channel 6 for your specific AP (`AA:BB:CC:DD:EE:FF`) and saves EAPOL handshake frames when a device connects or reconnects, allowing offline passphrase strength verification with `aircrack-ng -w /usr/share/wordlists/rockyou.txt captures/home-ap-01.cap`.

---

### IoT and Hardware Tools on Parrot

**1. Firmware Analysis and Extraction (`binwalk`)**
~~~bash
binwalk firmware.bin
binwalk -e firmware.bin
~~~
*What this tells you:* Scans a firmware binary for embedded filesystems (SquashFS, JFFS2, CPIO), compressed archives, and bootloaders, then extracts them (`-e`) for static inspection.

**2. SPI Flash Chip Reading (`flashrom`)**
~~~bash
flashrom -p ch341a_spi -r flash-backup.bin
~~~
*What this tells you:* Communicates with an external SPI programmer (such as a CH341A) to dump raw flash memory from an embedded board before making any modifications.

**3. UART Serial Console Interaction (`minicom`)**
~~~bash
sudo minicom -D /dev/ttyUSB0 -b 115200
~~~
*What this tells you:* Connects to a device's TX/RX UART pins via a USB-to-TTL adapter at `115200` baud to observe boot logs and test for exposed root shells.

**4. MQTT Broker Inspection (`mosquitto-clients`)**
~~~bash
mosquitto_sub -h 10.10.10.10 -p 1883 -t '#' -v
~~~
*What this tells you:* Subscribes to the wildcard topic (`#`) on an IoT MQTT broker to check whether telemetry or control messages are exposed without authentication.

---

### Reporting & Documentation

Good penetration testing fails without clear documentation. Findings are only useful if a developer or system administrator can reproduce and fix them.

- **Note-Taking (`CherryTree` or `Obsidian`):** Parrot ships with **CherryTree** (`cherrytree`) for hierarchical node-based notes, code blocks, and embedded images. Many practitioners also install **Obsidian** for fast Markdown-based notes stored directly inside the engagement folder.
- **Screenshots:** Use Parrot's built-in screenshot tool (`mate-screenshot -a` for area selection) and crop tightly around the relevant terminal output, HTTP request/response, or browser proof. Always include the target URL/IP and timestamp where helpful.
- **Timelines:** Maintain a running log of every active scan, configuration change, or test action with exact UTC/local timestamps so the client's SOC team can correlate your authorized traffic against their SIEM alerts.

---

## 6. Organising Engagements

Consistent directory hygiene prevents mixing client evidence and makes report writing dramatically faster.

### Recommended Folder Structure

~~~text
~/engagements/
└── 2026-03-acme-webapp/
    ├── 00-admin/
    │   ├── scope.md
    │   ├── rules-of-engagement.pdf
    │   └── daily-log.md
    ├── 01-recon/
    │   ├── nmap/
    │   ├── web-enum/
    │   └── osint/
    ├── 02-exploitation-poc/
    │   ├── requests/
    │   └── notes/
    ├── 03-evidence/
    │   └── screenshots/
    └── 04-deliverables/
        ├── draft-report.md
        └── ACME-WebApp-Pentest-Report-v1.0.pdf
~~~

### Scope File Template (`00-admin/scope.md`)

~~~markdown
# Engagement Scope — ACME Corp Web Application

- **Client:** ACME Corp
- **Authorization Contact:** Jane Doe (jane.doe@example.com)
- **Testing Window:** 2026-03-10 09:00 UTC to 2026-03-14 18:00 UTC
- **Source IP / VPN:** 198.51.100.42 (WireGuard Tunnel)

## In-Scope Assets
- `https://app.example.com` (Production Staging)
- `10.10.10.10` (API Gateway)

## Out-of-Scope / Restrictions
- `https://payments.example.com` (Third-party processor — DO NOT TEST)
- No Denial-of-Service (DoS), automated stress testing, or social engineering
- Stop immediately and notify contact if PII or production customer records are exposed
~~~

### Evidence Naming Convention

Name every screenshot and capture predictably so you can cross-reference them cleanly in your report:

~~~text
<finding-id>-<short-slug>-<step>.png

Examples:
F01-idor-user-profile-request.png
F01-idor-user-profile-response.png
F02-exposed-admin-panel-login.png
~~~

### Daily Log Template (`00-admin/daily-log.md`)

~~~markdown
# Engagement Activity Log

## 2026-03-10
- **09:05 UTC** — Connected to client VPN (`wg0`), verified source IP `198.51.100.42`.
- **09:15 UTC** — Started initial `nmap -sC -sV` TCP scan against `10.10.10.10`.
- **10:30 UTC** — Ran `ffuf` directory enumeration on `https://app.example.com` (rate-limited to 20 req/s).
- **14:10 UTC** — Identified unauthenticated access to `/api/v1/debug/metrics` (logged as Finding F01).
- **17:45 UTC** — Paused testing, backed up notes and `03-evidence/` to encrypted volume.
~~~

---

## 7. Troubleshooting Common Parrot Issues

- **Broken or Interrupted Updates:**
  If `parrot-upgrade` fails due to an interrupted download or dependency conflict, repair broken package states first, refresh package lists, and re-run the upgrade cleanly:
  ~~~bash
  sudo dpkg --configure -a
  sudo apt --fix-broken install
  sudo apt update && sudo parrot-upgrade
  ~~~
- **VM Display Scaling, Clipboard, or Drag-and-Drop Not Working:**
  Ensure the guest integration tools matching your hypervisor are installed and reboot the VM:
  - *VirtualBox:* Install `virtualbox-guest-x11` (and confirm bidirectional clipboard is enabled in VM settings).
  - *VMware:* Install `open-vm-tools` and `open-vm-tools-desktop`.
- **Missing Wi-Fi or GPU Drivers:**
  Linux kernels occasionally lack proprietary firmware blobs for newer wireless chipsets. Check kernel messages (`dmesg | grep -i firmware`) to see which `.bin` firmware file is missing, then install `firmware-linux-nonfree` or the specific chipset firmware package from the Debian/Parrot repositories.
- **APT Keyring or Repository Signature Errors:**
  Because Parrot tracks rolling Debian testing updates, signing keys rotate periodically. If `apt update` complains about an expired or missing GPG key, update the Parrot archive keyring package directly (`sudo apt update --allow-releaseinfo-change && sudo apt install parrot-archive-keyring`) or download the latest `parrot-archive-keyring` `.deb` from Parrot's official repository mirror.

---

## 8. Learning Path: Zero to Junior Pentester

A structured progression prevents tool-dependency and builds the underlying intuition needed when automated scanners find nothing.

1. **Computer & Networking Fundamentals:** Understand TCP/IP, subnetting, CIDR notation, DNS resolution, ARP, HTTP/HTTPS request/response lifecycles, TLS handshakes, and common ports/protocols.
2. **Linux Administration:** Master the bash shell, file permissions (`chmod`/`chown`), process management, systemd services, SSH key authentication, text processing (`grep`, `awk`, `sed`, `cut`, `jq`), and basic log inspection.
3. **Web Application Mechanics:** Learn how browsers handle cookies, JWTs, CORS, SOP (Same-Origin Policy), SQL queries, and server-side templates, then study the **OWASP Top 10** and **PortSwigger Web Security Academy**.
4. **Scripting with Bash and Python:** Automate repetitive recon pipelines in Bash and write small Python scripts using `requests`, `socket`, and `argparse` to interact with APIs, parse tool outputs, and build custom verification checks.
5. **Hands-On Practice Labs:**
   - **OverTheWire (Bandit & Natas):** Essential for Linux CLI fluency and foundational web security logic.
   - **TryHackMe:** Guided learning paths for beginners covering networking, Linux, Jr Penetration Tester, and Web Fundamentals.
   - **Hack The Box (Academy & Starting Point):** Realistic machines and structured modules for enumeration, privilege escalation, and Active Directory.
6. **Certifications Overview (Entry to Intermediate):**
   - **eJPT (INE Junior Penetration Tester):** Practical, hands-on entry-level exam covering host/network auditing and web basics.
   - **CompTIA PenTest+ / Security+:** Broad foundational security concepts and compliance/reporting terminology recognized by HR filters.
   - **PNPT (TCM Security):** Practical network penetration test focused on realistic OSINT, Active Directory exploitation, and delivering a professional report + live debrief.
   - **CPTS (Hack The Box):** Deep, rigorous technical certification testing thorough enumeration, chaining vulnerabilities, and enterprise reporting.
   - **OSCP (OffSec):** Industry-recognized benchmark emphasizing self-reliance, time management, and practical exploitation under pressure.

---

## 9. Free Tools by the Author

Explore open-source, browser-based privacy and security utilities built to run locally without uploading your sensitive files to third-party servers:

- **Security & Privacy Tools Hub:** https://shrijeetdev.github.io/
- **FirmwareLens:** https://shrijeetdev.github.io/firmware-lens/ — Client-side binary firmware triage tool featuring Shannon entropy visualization, embedded filesystem/signature detection, security string extraction, and hex inspection directly in your browser.
- **KeyLeak:** https://shrijeetdev.github.io/keyleak/ — Browser-local frontend secret and API key scanner designed to detect exposed tokens, credentials, and sensitive configuration patterns in source code and web assets.

---

## 10. Contributing and License

### Contributing
Contributions, corrections, and workflow improvements are welcome:
1. Fork the repository at https://github.com/shrijeetdev/parrot-os-field-guide
2. Create a feature branch (`git checkout -b improve-recon-notes`)
3. Keep all examples ethical, accurate, and scoped to safe placeholder targets (`10.10.10.10`, `example.com`, `scanme.nmap.org`)
4. Submit a clear Pull Request explaining your update

### License
This work is licensed under the **Creative Commons Attribution 4.0 International (CC BY 4.0)** license. You are free to share and adapt the material for any purpose, provided appropriate attribution is given to the author.

---

Maintained by Shrijeet Singh (https://shrijeetsingh.com). If this helped you, a star helps others find it.
