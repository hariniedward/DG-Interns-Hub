<div align="center">

<img src="../assets/dg-interns-hub.png" alt="DG Interns Hub" width="130">

# Week 7: Burp Suite Web Application Testing

**DG Interns Hub | Cybersecurity Internship**

<img src="../assets/github.png" alt="GitHub" width="46">

![Kali Linux](https://img.shields.io/badge/Kali%20Linux-Kali--CLI%20VM-111111?style=for-the-badge&logo=kalilinux&logoColor=white)
![VirtualBox](https://img.shields.io/badge/VirtualBox-Host--only%20network-555555?style=for-the-badge&logo=virtualbox&logoColor=white)
![Burp Suite](https://img.shields.io/badge/Burp%20Suite-Community%202026.11.3-111111?style=for-the-badge&logo=burpsuite&logoColor=white)
![ffuf](https://img.shields.io/badge/ffuf-directory%20discovery-555555?style=for-the-badge)
![SecLists](https://img.shields.io/badge/SecLists-common.txt-111111?style=for-the-badge)
![DVWA](https://img.shields.io/badge/DVWA-Low-555555?style=for-the-badge)
![Juice Shop](https://img.shields.io/badge/OWASP%20Juice%20Shop-20.5.0-111111?style=for-the-badge&logo=owasp&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-v24.22.2-555555?style=for-the-badge&logo=nodedotjs&logoColor=white)
![Apache](https://img.shields.io/badge/Apache-2.4.69-111111?style=for-the-badge&logo=apache&logoColor=white)
![MariaDB](https://img.shields.io/badge/MariaDB-DVWA%20database-555555?style=for-the-badge&logo=mariadb&logoColor=white)
![PHP](https://img.shields.io/badge/PHP-DVWA%20runtime-111111?style=for-the-badge&logo=php&logoColor=white)
![Chrome](https://img.shields.io/badge/Chrome-FoxyProxy-555555?style=for-the-badge&logo=googlechrome&logoColor=white)
![Windows](https://img.shields.io/badge/Windows%2011-host%20laptop-111111?style=for-the-badge&logo=windows11&logoColor=white)

</div>

---

| | |
|---|---|
| **Intern** | Harini E |
| **Intern ID** | DG/15/OCT/CYBER/040 |
| **Position** | Cyber Security Intern |
| **Week** | 7 |
| **Prepared** | 6 December 2026 |
| **Lab** | Kali-CLI (hosts DVWA and Juice Shop) in VirtualBox, on an isolated Host-only network (192.168.56.0/24) |

## 1. Overview

In Week 7, I learned how to test web applications with Burp Suite Community. I set up Burp and Chrome so I could read and edit my own traffic, mapped OWASP Juice Shop and DVWA, proved three vulnerabilities by hand in Repeater with one Intruder run, ran ffuf directory discovery against both targets, and scored five findings with CVSS v3.1 in a VAPT report. TestPHP was in scope but never loaded from my network, so I could not test it. I also answered eight theory questions, completed six PortSwigger labs and one TryHackMe room with a writeup for each, and shared two LinkedIn posts. I used only free tools.

| Part | Result |
|---|---|
| Theory answers | One file for each of the 8 questions, in the Notes folder |
| Task 1: Setup and interception | Completed. Burp installed, certificate trusted by Windows, DVWA login intercepted and forwarded |
| Task 2: Recon and mapping | Completed for Juice Shop and DVWA. TestPHP was unreachable |
| Task 3: Vulnerability testing | Completed. 3 findings proved in Repeater, plus one Intruder Sniper run |
| Task 4: Directory discovery | Completed. ffuf with SecLists on Juice Shop (9 hits) and DVWA (21 hits) |
| VAPT report | Completed. 13-page report with 5 scored findings in the VAPT Report folder |
| Cheat sheet | Completed. HTTP Header or Status Code, Security Meaning, What to Test |
| PortSwigger and TryHackMe writeups | Completed. 6 PortSwigger labs and 1 TryHackMe room, one writeup for each, in the Writeups folder |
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
Week 7/
├── README.md                              This file
├── Week7_Internship_Report.pdf            Weekly report
├── Week7-Presentation-Harini.pptx         Weekly presentation
├── Notes/                                 Theory answers, one file for each question (8 files)
├── Writeups/                              6 PortSwigger lab writeups and 1 TryHackMe room writeup
├── Findings/                              The Task 1 to 4 documents and the finding evidence
│   ├── burp-setup-and-interception.pdf
│   ├── burp-recon-and-site-mapping.pdf
│   ├── burp-vulnerability-testing.pdf
│   ├── burp-directory-discovery.pdf
│   └── Burp Screenshots/                  Proxy, Repeater, Intruder, site map and ffuf screenshots
├── VAPT Report/                           VAPT report (Week7_VAPT_Report.pdf)
└── Cheat Sheet/                           HTTP Header or Status Code cheat sheet
```

## 3. Lab environment

I did the Week 7 work on one VirtualBox VM, Kali-CLI, on a Host-only network with no internet. It hosts DVWA at security level Low and OWASP Juice Shop 20.5.0 on port 3000. Kali had no Docker, so I installed Node v24.22.2 and ran Juice Shop from its release package. I bring Kali's NAT adapter (`eth0`) down every session with `sudo ip link set eth0 down`, and only brought it up briefly to install Node, ffuf, gobuster and SecLists. Burp Suite and Chrome run on my Windows laptop.

| Machine | Address | Role |
|---|---|---|
| Kali-CLI | 192.168.56.101 | Hosts DVWA (`/dvwa`) and Juice Shop (port 3000), runs ffuf |
| Windows laptop | 192.168.56.1 | Runs Burp Suite Community and Chrome with FoxyProxy |

| Tool | What I used it for |
|---|---|
| Burp Suite Community v2026.11.3 | Intercepting proxy, site map, Repeater and Intruder |
| FoxyProxy | Sends Chrome's traffic to Burp's listener on 127.0.0.1:8080 |
| ffuf v2.3.0 and SecLists | Directory discovery with `common.txt`, 4752 requests per pass |
| gobuster v3.8.2 | Installed as an alternative to ffuf, but not run |
| DVWA and Juice Shop | The two deliberately vulnerable targets |
| Apache, MariaDB, PHP | The web stack that DVWA runs on |

All tools used are free, as the task rules require.

## 4. Theory notes

The theory answers are in the [`Notes`](Notes) folder, one file for each question.

| # | Notes file |
|---|---|
| 1 | How an Intercepting Proxy Works |
| 2 | Burp Suite Modules |
| 3 | HTTP in Depth |
| 4 | Recon and Mapping |
| 5 | Directory and Endpoint Discovery |
| 6 | Intruder Attack Types |
| 7 | Broken Access Control and IDOR |
| 8 | Anatomy of a Professional Finding |

## 5. Hands-on tasks

### Task 1: Setup and interception

I installed Burp on drive C, because drive E was almost full, added FoxyProxy to Chrome with a profile for `127.0.0.1:8080`, and checked that the proxy listener was running. Chrome blocked the certificate download from `http://burpsuite`, so I exported the certificate from Burp's own settings and installed it into the Windows Trusted Root store. My first interception caught Chrome's background traffic, so I added DVWA to the Target scope and ticked the rule URL Is in target scope. Then I intercepted `POST /dvwa/login.php`, forwarded it and got `302 Found` to `index.php`. The full steps are in `burp-setup-and-interception.pdf` in [`Findings`](Findings).

### Task 2: Recon and site mapping

I browsed Juice Shop and DVWA through Burp and read the site map for endpoints, parameters, cookies, response headers and the technology stack. A site map only shows what I visit, so I kept that in mind for Task 4.

| Target | What I found |
|---|---|
| Juice Shop | 7 endpoint entries, such as `/rest/admin/application-configuration`, `/rest/products/search?q=` and `/rest/user/whoami?fields=`. Parameters `q`, `fields` and the product number. Several security headers and no `Server` header |
| DVWA | 5 endpoint entries and 19 vulnerability folders. Parameters `id`, `Submit`, `username`, `password`, `Login` and `user_token`. Cookies `PHPSESSID` and `security=low`. `Server: Apache/2.4.69 (Debian)` |
| TestPHP | Not mapped. `ERR_CONNECTION_TIMED_OUT` with and without the proxy |

The details are in `burp-recon-and-site-mapping.pdf` in [`Findings`](Findings).

### Task 3: Vulnerability testing

I tested DVWA at security level Low and proved each finding in Repeater.

| Finding | Payload or method | Result | Score |
|---|---|---|---|
| SQL Injection | `1' OR '1'='1` in the `id` parameter, URL-encoded | Returned all 5 users instead of one | 8.1 High |
| Reflected XSS | Encoded `<script>alert(1)</script>` in the `name` parameter | Script tag reflected unescaped, with `X-XSS-Protection: 0` | 5.4 Medium |
| Weak session ID | Clicked Generate four times, watched `dvwaSession` | Cookie went 1, 2, 3, 4 | 9.1 Critical |

I also ran one Intruder Sniper attack with 5 payloads against the SQL injection `id` parameter. The response lengths (4931, 864, 5219, 4871, 4956) showed the injection without reading each page. The full working is in `burp-vulnerability-testing.pdf` in [`Findings`](Findings).

### Task 4: Directory and endpoint discovery

I ran ffuf with the SecLists wordlist `common.txt` at 5 threads and 15 requests per second, with the match filter `-mc 200,204,301,302,307,401,403`.

| Target | Result |
|---|---|
| Juice Shop | 9 hits, including `/ftp`, `/assets`, `/media`, `/robots.txt` and `/security.txt`. I opened `/ftp` through Burp: a directory listing of one folder and ten files, whose contents I did not open |
| DVWA | 21 hits, 17 of them not in my Task 2 map, including `.git`, `.git/HEAD`, `.git/config` and `php.ini`. I opened only `.git/HEAD`, which returned `ref: refs/heads/master` |

The details are in `burp-directory-discovery.pdf` in [`Findings`](Findings).

### VAPT report and cheat sheet

The 13-page VAPT report in [`VAPT Report`](VAPT%20Report) rates five findings, and the overall risk is Critical.

| ID | Finding | Target | Score | Severity |
|---|---|---|---|---|
| F-03 | Weak / predictable session ID | DVWA | 9.1 | Critical |
| F-01 | SQL Injection | DVWA | 8.1 | High |
| F-04 | Exposed `.git` folder | DVWA | 7.5 | High |
| F-05 | Unauthenticated `/ftp` directory listing | Juice Shop | 7.5 | High |
| F-02 | Reflected XSS | DVWA | 5.4 | Medium |

I expected the SQL injection to be the biggest finding, but the session ID scored higher, because it needs no login (Privileges Required: None). The cheat sheet in [`Cheat Sheet`](Cheat%20Sheet) is the table the task asked for, titled HTTP Header or Status Code, Security Meaning, What to Test.

### PortSwigger and TryHackMe writeups

The [`Writeups`](Writeups) folder has one writeup for each lab or room.

| Platform | Lab or room |
|---|---|
| PortSwigger, Access control | Unprotected Admin Functionality |
| PortSwigger, Access control | Unpredictable Admin URL |
| PortSwigger, Authentication | Username Enumeration |
| PortSwigger, Authentication | 2FA Simple Bypass |
| PortSwigger, File path traversal | File Path Traversal |
| PortSwigger, OS command injection (optional) | OS Command Injection |
| TryHackMe | Burp Suite: Repeater |

## 6. Problems and solutions

| Problem | Solution |
|---|---|
| The Burp installer warned about free space | I had picked drive E, which was almost full, so I installed on drive C |
| Chrome blocked the Burp certificate download | I exported the certificate from Burp's settings and installed it from there |
| Burp caught Google and claude.ai requests instead of my login | I added DVWA to the Target scope and ticked URL Is in target scope |
| Burp and DVWA settings kept disappearing | Burp's temporary project forgets everything and DVWA resets to Impossible after a restart, so I reset both each session |
| Juice Shop would not install | Kali had no Docker or Node. I ran `apt update`, installed Node 24 and used the release package |
| My first SQL injection got 400 Bad Request | I URL-encoded the payload |
| My first ffuf scan on Juice Shop gave thousands of identical hits, then Juice Shop stopped | It answers 200 for almost any path, and the fast scan most likely ran it out of memory. I filtered that response size, restarted it with a bigger memory limit and rescanned slowly |
| TestPHP never loaded | I reported it as unreachable and did not invent results |

## 7. Safety and privacy

- All testing was done on my own VM in an isolated Host-only network.
- DVWA and Juice Shop are deliberately vulnerable and were never exposed outside the lab.
- Kali's NAT adapter stayed down except for short installs.
- TestPHP never answered, so I made no requests that reached it.
- For the `.git` folder and the `/ftp` listing, I opened one page each and no other files.
- Only lab data was touched.

## 8. What I learned

- A site map only shows what I clicked, so ffuf found two exposures my browsing never surfaced.
- A fast scan can knock a target over, so automated tools need rate limits.
- CVSS scores the attack path and its preconditions, not how serious the outcome sounds.
- A response length can be evidence on its own, as the Intruder results showed.

**Limits of this week's work**

- TestPHP was never tested, because it did not load from my network.
- The weak session ID is shown to be sequential, but I did not hijack a second real session.
- The `.git` folder and the `/ftp` listing were each confirmed by opening one page only.
- Both ffuf scans used one wordlist and no file extensions, so a path ffuf did not report is not proven absent.
- All findings come from two deliberately vulnerable lab applications, so the scores describe lab conditions.

## LinkedIn posts

- Concept post: https://lnkd.in/p/gsfpd24D
- Weekly post: https://lnkd.in/p/gYiFa735

---

<div align="center">

*Prepared by Harini for the DG Interns Hub Cyber Security Internship, Week 7.*

</div>
