<div align="center">

<img src="../assets/dg-interns-hub.png" alt="DG Interns Hub" width="130">

# Week 8: Network VAPT and Purple-Team Capstone

**DG Interns Hub | Cybersecurity Internship**

<img src="../assets/github.png" alt="GitHub" width="46">

![Kali Linux](https://img.shields.io/badge/Kali%20Linux-attacker-111111?style=for-the-badge&logo=kalilinux&logoColor=white)
![VirtualBox](https://img.shields.io/badge/VirtualBox-Host--only%20network-555555?style=for-the-badge&logo=virtualbox&logoColor=white)
![Nmap](https://img.shields.io/badge/Nmap-7.991-111111?style=for-the-badge)
![Nessus](https://img.shields.io/badge/Nessus-Essentials-555555?style=for-the-badge)
![Metasploit](https://img.shields.io/badge/Metasploit-v6.5.12--dev-111111?style=for-the-badge)
![Snort](https://img.shields.io/badge/Snort-3.12.2.0-555555?style=for-the-badge)
![Splunk](https://img.shields.io/badge/Splunk-Enterprise-111111?style=for-the-badge&logo=splunk&logoColor=white)
![Sysmon](https://img.shields.io/badge/Sysmon-Windows-555555?style=for-the-badge)

</div>

---

| | |
|---|---|
| **Intern** | Harini E |
| **Intern ID** | DG/15/OCT/CYBER/040 |
| **Position** | Cyber Security Intern |
| **Week** | 8 (capstone) |
| **Lab** | Kali-CLI (attacker), Metasploitable2 (target), Ubuntu-lab (Snort sensor) and a Windows host (Splunk and Sysmon), on an isolated VirtualBox Host-only network (192.168.56.0/24) |

## 1. Overview

Week 8 was the capstone. I enumerated Metasploitable2 with Nmap, scanned it with Nessus Essentials and compared the two, then reached root through two of its services to prove access. After that I switched to the blue-team side. I repeated an SSH brute force, an Nmap scan and one Atomic Red Team test against my Week 3 and Week 4 Snort and Splunk setup, found two real detection gaps and closed both with a new Snort rule and a new Splunk alert. I used only free tools.

| Part | Result |
|---|---|
| Theory answers | One file for each of the 9 questions, in the Notes folder |
| Task 1: Nmap enumeration | 27 open ports, with a suspected-CVE table |
| Task 2: Vulnerability scan | Nessus Essentials: 10 Critical, 6 High, 25 Medium, 8 Low, 137 Info, compared with Task 1 |
| Task 3: Controlled exploitation | Root access proven on two services with `id` and `hostname`. VM restored from a snapshot |
| Task 4: Purple-team detection | Hydra, Nmap and Atomic test T1059.001-17 checked against Snort and Splunk |
| Task 5: Close the gaps | New Snort rule 1000005 and a new Splunk alert for encoded PowerShell |
| Task 6: Coverage matrix | 17 rows, in the Cheat Sheet folder |
| Task 7: Capstone package | 16-page report, 12-slide presentation, demo and this README |
| TryHackMe writeups | 5 rooms, one writeup for each |
| LinkedIn | 2 posts |

## 2. Folder map

```
Week 8/
├── README.md                                  This file
├── Notes/                                     Theory answers, one file for each question (9 files)
├── Writeups/                                  5 TryHackMe room writeups
├── Findings/                                  Task 1 to 5 documents and evidence screenshots
├── Capstone/
│   ├── Week8_Capstone_Report.pdf              Capstone report
│   └── Week8_Capstone_Presentation.pptx       12-slide presentation
├── Detections/
│   ├── snort_rule_1000005.rules               New Snort rule
│   └── splunk_alert_encoded_powershell.spl    New Splunk alert query
└── Cheat Sheet/                               Detection coverage matrix
```

## 3. Theory notes

| # | Notes file |
|---|---|
| 1 | Network Pentest Methodology |
| 2 | Nmap NSE and Service Enumeration |
| 3 | Metasploit Architecture |
| 4 | Vulnerability Scanning vs Exploitation |
| 5 | Linux Privilege Escalation Concepts |
| 6 | Password Attacks and Defenses |
| 7 | Purple Teaming |
| 8 | Reporting and Risk Prioritisation |
| 9 | MITRE ATT&CK Mapping of My Capstone |

## 4. Hands-on tasks

### Part A: Attack findings

Nmap with `-sV -sC -p-` found 27 open ports in about three minutes. Nessus Essentials confirmed what I flagged by hand and added depth: it logged in to VNC, confirmed the bind shell and the world-readable NFS shares, and identified the OS as Ubuntu 8.04. I found no false positives among the Critical and High findings. For the exploitation task I only proved access with `id` and `hostname`, took no destructive action and restored the VM from the `pre-task3-exploitation` snapshot.

| ID | Finding | CVSS v3.1 | Severity |
|---|---|---|---|
| A-01 | vsftpd 2.3.4 backdoor (port 21) | 9.8 | Critical |
| A-02 | Samba 3.0.20 command execution (port 139) | 9.8 | Critical |
| A-03 | Bind shell open on port 1524 | 9.8 | Critical |
| A-04 | VNC weak password (port 5900) | 9.8 | Critical |
| A-05 | NFS world-readable shares (port 2049) | 7.5 | High |

### Part B: Detection

| Attack | What my tools saw | Existing rule fired? |
|---|---|---|
| SSH brute force (Hydra) | 10 failed logins in under a second in `auth.log` | Only a loose rule (Snort 1000002) |
| Nmap SYN scan | Snort 1000004 alerts | Yes |
| Atomic T1059.001-17 | Sysmon Event ID 1 with the base64 command line | No alert existed |

I closed the two gaps with the files in [`Detections`](Detections): Snort rule `1000005` (5 or more connections to port 22 in 10 seconds) and a Splunk alert that runs every 5 minutes for encoded PowerShell. I validated both by repeating the attack.

## 5. Problems and solutions

| Problem | Solution |
|---|---|
| Kali-CLI had too little disk and RAM for a scanner | Installed Nessus Essentials on the Windows host |
| VirtualBox restored the wrong snapshot at first | Waited for the snapshot operation to finish, then restored again |
| New Snort rule showed zero matches | Snort 3 writes to `~/alert_fast.txt`, and I was reading a stale file |
| Duplicate Snort processes gave inconsistent alerts | Killed them all and ran exactly one before each attack |
| SSH alert noise hid the real attack | Filtered by source IP and timestamp |

## 6. Safety and privacy

- All testing was done on my own VMs in an isolated Host-only network.
- Metasploitable2 is deliberately vulnerable and was never exposed outside the lab.
- I took a snapshot before exploitation and restored it afterwards.
- No passwords, keys or personal data are in this repository. The Hydra password is hidden in the screenshots.

## 7. What I learned

- A known CVE and a module are not the same as a working exploit.
- A rule firing is not the same as detecting the right thing.
- Having telemetry is not the same as having a detection.
- A lifetime alert count mixes weeks, so counts must be isolated by timestamp.

**Limits of this week's work**

- Metasploitable2 had no monitoring agent, so the red-team and blue-team halves ran on different hosts.
- The new Snort rule also fires on a busy normal SSH session.
- The Samba root result may not hold on every vulnerable instance.
- All findings come from a deliberately vulnerable lab, so the scores describe lab conditions.

## 8. LinkedIn posts

- Concept post: https://lnkd.in/p/gCuvu4Mk
- Final post: https://lnkd.in/p/gHwVD4tb

---

<div align="center">

*Prepared by Harini for the DG Interns Hub Cyber Security Internship, Week 8.*

</div>
