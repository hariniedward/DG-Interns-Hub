<div align="center">

<img src="../assets/dg-interns-hub.png" alt="DG Interns Hub" width="130">

# Week 6: Web Security and VAPT Basics

**DG Interns Hub | Cybersecurity Internship**

<img src="../assets/github.png" alt="GitHub" width="46">

![Kali Linux](https://img.shields.io/badge/Kali%20Linux-Kali--CLI%20VM-111111?style=for-the-badge&logo=kalilinux&logoColor=white)
![VirtualBox](https://img.shields.io/badge/VirtualBox-Host--only%20network-555555?style=for-the-badge&logo=virtualbox&logoColor=white)
![DVWA](https://img.shields.io/badge/DVWA-Low%20%26%20Medium-111111?style=for-the-badge)
![Metasploitable](https://img.shields.io/badge/Metasploitable%202-isolated%20target-555555?style=for-the-badge&logo=rapid7&logoColor=white)
![OWASP ZAP](https://img.shields.io/badge/OWASP%20ZAP-Spider%20%2B%20Active%20Scan-111111?style=for-the-badge&logo=owasp&logoColor=white)
![Hydra](https://img.shields.io/badge/Hydra-brute%20force-555555?style=for-the-badge)
![nmap](https://img.shields.io/badge/nmap-service%20scan-111111?style=for-the-badge)
![Apache](https://img.shields.io/badge/Apache-2.4.69-555555?style=for-the-badge&logo=apache&logoColor=white)
![MariaDB](https://img.shields.io/badge/MariaDB-DVWA%20database-111111?style=for-the-badge&logo=mariadb&logoColor=white)
![PHP](https://img.shields.io/badge/PHP-DVWA%20runtime-555555?style=for-the-badge&logo=php&logoColor=white)
![Chrome](https://img.shields.io/badge/Chrome-DevTools-111111?style=for-the-badge&logo=googlechrome&logoColor=white)
![Windows](https://img.shields.io/badge/Windows%2011-host%20laptop-555555?style=for-the-badge&logo=windows11&logoColor=white)

</div>

---

| | |
|---|---|
| **Intern** | Harini E |
| **Intern ID** | DG/15/OCT/CYBER/040 |
| **Position** | Cyber Security Intern |
| **Week** | 6 |
| **Prepared** | 29 November 2026 |
| **Lab** | Kali-CLI (hosts DVWA) and Metasploitable 2 VMs in VirtualBox, on an isolated Host-only network (192.168.56.0/24) |

## 1. Overview

In Week 6, I learned the basics of web security and VAPT (vulnerability assessment and penetration testing). I set up DVWA on my Kali VM and a separate Metasploitable 2 VM, both on an isolated Host-only network. I ran an automated OWASP ZAP scan against DVWA, then tested SQL Injection, XSS, Command Injection, File Upload and Brute Force by hand at the Low and Medium security levels, scored three findings with CVSS v3.1, and compared what the scanner found with what I found manually. I also made a cheat sheet and a scanner vs manual writeup, and shared two LinkedIn posts. I also completed four PortSwigger labs and the TryHackMe SQL Injection room, with one writeup for each. I used only free tools.

| Part | Result |
|---|---|
| Theory answers | One file for each question, in the Notes folder |
| Task 1: Network setup | Completed. DVWA on Kali, Metasploitable 2 deployed, both isolated and scanned with nmap |
| Task 2: OWASP ZAP scan | Completed. Spider and Active Scan, 19,904 requests, 1,069 alerts, top 5 judged true or false positive |
| Task 3: Manual testing | Completed at Low and Medium, with a bypass tried for every Medium filter |
| Task 5: CVSS scoring | Completed. 3 findings scored with the full formula working, Theory Q8 answered in the same document |
| Cheat sheet | Completed. 12 rows of vulnerability, payload, tool and fix |
| Scanner vs manual writeup | Completed. Compares ZAP's results against my manual findings |
| PortSwigger and TryHackMe writeups | Completed. 4 PortSwigger labs and 1 TryHackMe room, one writeup for each, in the Writeups folder |
| VAPT report | Completed. 9-page report and 8-slide presentation in the VAPT Report folder |
| LinkedIn posts | 2 posts |

## Contents

1. [Overview](#1-overview)
2. [Folder map](#2-folder-map)
3. [Lab environment](#3-lab-environment)
4. [Theory notes](#4-theory-notes)
5. [Hands-on tasks](#5-hands-on-tasks)
6. [Problems and solutions](#6-problems-and-solutions)
7. [Safety and privacy](#7-safety-and-privacy)
8. [What I learned](#8-what-i-learned)
9. [LinkedIn posts](#linkedin-posts)

## 2. Folder map

```
Week 6/
├── README.md                          This file
├── Week6_Internship_Report.pdf        Weekly report
├── Week6-Presentation-Harini.pptx     Weekly presentation
├── Notes/                             Theory answers, one file for each question
├── Writeups/                          4 PortSwigger lab writeups and 1 TryHackMe room writeup
├── Findings/                          All screenshots (prefixed t1-, t2-, t3-)
│                                      and the finding write-up for every task
├── Payloads/                          payloads.txt
├── VAPT Report/                       Week6_VAPT_Report.pdf and
│                                      Week6-VAPT-Presentation.pptx (8 slides)
└── Cheat Sheet/                       Week6_Cheat_Sheet.pdf
```

## 3. Lab environment

I did the Week 6 work on two VirtualBox VMs. Kali-CLI hosts DVWA, which I installed by hand with Apache, MariaDB and PHP, instead of using the apt package. Metasploitable 2 is a separate VM. Both sit on a Host-only network with no internet, and I bring Kali's NAT adapter (`eth0`) down every session so only the Host-only adapter stays up.

| Machine | Address | Role |
|---|---|---|
| Kali-CLI | 192.168.56.101 | Hosts DVWA, runs ZAP, Hydra, nmap and Chrome |
| Metasploitable 2 | 192.168.56.104 | Second isolated target, used for the Task 1 nmap check |

| Tool | What I used it for |
|---|---|
| DVWA | The deliberately vulnerable web app for all the manual tests |
| OWASP ZAP | Spider and Active Scan, plus Request and Response inspection |
| Hydra | Dictionary attack against the DVWA login form |
| nmap | Confirmed both targets and their open services |
| Chrome DevTools | Network and Console tabs for evidence after ZAP's session reset |
| Apache, MariaDB, PHP | The web stack that DVWA runs on |

All tools used are free, as the task rules require.

## 4. Theory notes

The theory answers are in the [`Notes`](Notes) folder, one file for each question. Question 8 on CVSS is answered inside `Week6_Task5_CVSS_Scoring.pdf`.

## 5. Hands-on tasks

### Task 1: Network setup and isolation

I deployed DVWA on Kali-CLI and a new Metasploitable 2 VM on the Host-only adapter only. I brought `eth0` down with `sudo ip link set eth0 down`, and pinging 8.8.8.8 failed on both machines. I then ran `nmap -sV` from Kali against both targets to confirm them and their open services. The network details are in `t1-network-config.txt` in [`Findings`](Findings).

### Task 2: Automated scan with OWASP ZAP

I logged in to DVWA through ZAP's own browser and limited the scope to DVWA, excluding `logout.php`, `setup.php` and `security.php` so the scan could not log me out, reset the database or change the security level. The Spider and the Active Scan sent 19,904 requests and raised 1,069 alerts.

| # | Alert | Risk | My verdict |
|---|---|---|---|
| 1 | SQL Injection | High | False positive. The 3 instances were on xss_d, csp and weak_id, not the real sqli module |
| 2 | Apache Version Disclosure | High | Partly true. The disclosure is real, but the High severity is unconfirmed |
| 3 | Absence of Anti-CSRF Tokens | Medium | True positive. No token in any DVWA form |
| 4 | Application Error Disclosure | Medium | False positive. The text was inside README files, not a live error |
| 5 | XSLT Injection | Medium | False positive. The doc parameter only picks a help page |

Full detail for each alert is in `t2-zap-top5-alerts.txt` in [`Findings`](Findings).

### Task 3: Manual vulnerability testing

For every Medium-level filter, I tried at least one bypass instead of stopping at the first block.

| Type | Low | Medium and my bypass |
|---|---|---|
| SQL Injection | `1' OR '1'='1` dumped all 5 users | The form became a dropdown with POST. A crafted POST caused a fatal `mysqli_sql_exception` |
| XSS (Reflected) | `<script>alert('XSS')</script>` executed | The exact tag was stripped, but `<ScRiPt>alert('XSS3')</ScRiPt>` bypassed the case-sensitive filter |
| Command Injection | `127.0.0.1 && cat /etc/passwd` leaked the file | `&&` was blocked, but a single `&` bypassed it |
| File Upload | A one-line web shell gave remote code execution, `uid=33(www-data)` | `shell.php.jpg` was accepted by the filter but not run as PHP on this server. A partial result |
| Brute Force | Hydra found `admin:password` in under 2 seconds | Found again in about 8 seconds. No real lockout or CAPTCHA |

Every payload, the DVWA level and the result are logged line by line in `payloads.txt` in [`Payloads`](Payloads). Screenshots and finding files are in [`Findings`](Findings).

### Task 5: CVSS scoring

I scored three findings with CVSS v3.1 and worked the formulas by hand. The full working is in `Week6_Task5_CVSS_Scoring.pdf`.

| Finding | Score | Severity |
|---|---|---|
| SQL Injection (Low) | 8.1 | High |
| Command Injection (Low) | 8.8 | High |
| File Upload to RCE (Low) | 8.8 | High |

I expected File Upload to be Critical, but it needs a DVWA login (Privileges Required: Low), so the formula keeps it at High.

### Cheat sheet and scanner vs manual

| File | Content |
|---|---|
| `Week6_Cheat_Sheet.pdf` | 12 rows: each vulnerability, the exact payload, the tool and the fix |
| `Week6_Scanner_vs_Manual.pdf` | What ZAP missed and why, covering the real SQL Injection endpoint it never flagged, the types it found no instances of, and the gzip-compression issue I hit with Hydra |

## 6. Problems and solutions

| Problem | Solution |
|---|---|
| Kali-CLI kept going to Aborted | Windows RAM was above 85 percent, made worse by leftover Week 4 Splunk processes. I stopped them, closed other apps and brought usage down to about 70 percent |
| I lost the right row in ZAP's History | Chrome's background requests cluttered it. I used the Search tab and looked for `%27` in the URL |
| ZAP's session reset to blank | I switched to Chrome DevTools, Network tab, for the evidence |
| Chrome blocked pasting into the Console | I typed `allow pasting` first, then pasted the command |
| The File Upload bypass was not full RCE | I confirmed with view-source that the file was served as plain text and documented it as a partial result |
| Google Drive removed one saved file | The scanner most likely flagged the literal web shell code. I described the payload in words and it saved normally |
| My first PDF template used the wrong colours | I sampled the exact colours from my Week 5 PDFs and rebuilt all three |
| Section banners did not fit narrow tables | I made the banner width come from the table's own column widths |

## 7. Safety and privacy

- All testing was done on my own VMs in an isolated Host-only network with no internet access.
- DVWA and Metasploitable 2 are deliberately vulnerable and were never exposed outside the lab.
- ZAP's scan was limited to DVWA, so it could not touch anything else.
- I never clicked Restore or Discard on Kali-CLI, because that would erase DVWA.

## 8. What I learned

- A scanner and manual testing catch different things for different reasons, not just different amounts. ZAP missed the real SQL Injection endpoint and found none of Command Injection, File Upload or Brute Force.
- A bypassed Medium filter does not always mean full exploitation. I wrote down both halves of the File Upload result.
- CVSS scores the attack path and its preconditions, not how severe the outcome feels.

**Limits of this week's work**

- The PortSwigger and TryHackMe writeups are training labs, not my own DVWA targets, so I did not score them with CVSS.
- The File Upload Medium finding is partial: the filter is weak, but RCE was not achieved on this server.
- ZAP's scope was DVWA only, so it says nothing about Metasploitable 2, which was used for the Task 1 isolation and nmap check.

## LinkedIn posts

- Concept post: https://lnkd.in/p/gqCqwBXS
- Weekly post: https://lnkd.in/p/gZVqsGHE

---

<div align="center">

*Prepared by Harini for the DG Interns Hub Cyber Security Internship, Week 6.*

</div>
