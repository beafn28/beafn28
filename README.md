# 👩‍💻 Welcome to my GitHub!
![Encabezado de GitHub](https://github.com/beafn28/beafn28/raw/main/github-header-banner.png)

## 🖥️ Whoami

- **Beatriz Fresno Naumova**
- **Junior Pentester** at **Advens**
- Final-year **Computer Engineering** student

## 🎯 Focus
- Identification and exploitation of **vulnerabilities** in:
  - Web applications
  - Software
  - Infrastructure across **public institutions and private organizations**

- **Vulnerability Research**:
  - CVE discovery and publication
  - Proof of Concept (PoC) development
- Active participation in **CTF (Capture The Flag)** competitions as continuous offensive security training
- I am in a continuous learning process, expanding my technical skills through hands-on practice and progressively advanced cybersecurity certifications.

## 🧪 Community & Learning

- **Host of [Hack The Box Salamanca](https://www.meetup.com/es-es/hack-the-box-meetup-salamanca-es/)**, a Spanish-speaking ethical hacking community:
  - Practical and theoretical sessions
  - Technical talks
  - Collaborative challenge solving
- I enjoy working as a **security researcher**, discovering vulnerabilities in:
  - Web applications
  - Software
  - Infrastructure of both public and private institutions and reporting them **responsibly**
- Creator of custom vulnerable machines for training platforms:
  - **The Hacker Labs**: *Facultad*, *CryptoLabyrinth*, *Bancarrota*, *Requien Cipher*
  - **DockerLabs**: *Elevator*, *Pequeñas Mentirosas*
- Member of the **INCIBE Cybercooperators Program**
- Interested in the impact of **quantum computing** on cybersecurity
- I share **writeups, projects, scripts, and tools** on my blog as part of continuous learning

## 🧠 What you'll find here

- Technical writeups from various cybersecurity platforms published on my GitHub
- Scripts designed to automate and optimize CTF challenge solving
- Personal projects and experimentation in offensive security and quantum computing

## 🚨 Public Vulnerability Research

### CERT/CC Vulnerability Notes

- **VU#226679** – Microsoft WinRE allows for bypass of UEFI/BIOS password enforcement

  - Coordinated disclosure published by CERT/CC

  - Affects Windows Recovery Environment (WinRE) implementations where firmware protections may not be consistently enforced during recovery boot paths
  - [CVE-2026-116638](https://www.cve.org/CVERecord?id=CVE-2026-116638)

  - Research article: https://beafn28.es/articulos/winre-uefi-bypass

  - CERT/CC Advisory: https://kb.cert.org/vuls/id/226679
### CVEs

- **[CVE-2025-52392](https://nvd.nist.gov/vuln/detail/CVE-2025-52392)** - Brute-force login vulnerability (Soosyze CMS)
- **[CVE-2025-60427](https://nvd.nist.gov/vuln/detail/CVE-2025-60427)** - Broken access control (LibreTime)
- **[CVE-2025-12630](https://www.cve.org/CVERecord?id=CVE-2025-12630)** - Arbitrary option disclosure (WordPress plugin)
- **[CVE-2025-11699](https://kb.cert.org/vuls/id/633103)** - Insufficient session cookie invalidation (nopCommerce)
- **[CVE-2025-64746](https://www.cve.org/CVERecord?id=CVE-2025-64746)** - Improper permission handling (Directus)
- **[CVE-2025-71164](https://www.cve.org/CVERecord?id=CVE-2025-71164)** - Reflected XSS in editor component (Typesetter CMS ≤ 5.1)
- **[CVE-2025-71165](https://www.cve.org/CVERecord?id=CVE-2025-71165)** - Reflected XSS in admin interface (Tools / Status) (Typesetter CMS ≤ 5.1)
- **[CVE-2025-71166](https://www.cve.org/CVERecord?id=CVE-2025-71166)** - Reflected XSS in admin status messages (Typesetter CMS ≤ 5.1)
- **[CVE-2025-15549](https://www.cve.org/CVERecord?id=CVE-2025-15549)** – Stored XSS via SVG upload in File Management (FluentCMS ≤ 0.0.5)
- **[CVE-2025-15550](https://www.cve.org/CVERecord?id=CVE-2025-15550)** – Cross-Site Request Forgery in GraphQL endpoint (birkir prime ≤ 0.4.0.beta.0)
- **[CVE-2025-71177](https://www.cve.org/CVERecord?id=CVE-2025-71177)** – Stored XSS via package creation and search functionality (LavaLite CMS ≤ 10.1.0)
- **[CVE-2026-27741](https://www.cve.org/CVERecord?id=CVE-2026-27741)** – Cross-Site Request Forgery in Plugin and Theme Management endpoints (Bludit ≤ 3.16.1)
- **[CVE-2026-27742](https://www.cve.org/CVERecord?id=CVE-2026-27742)** – Stored XSS in post content (Bludit ≤ 3.16.2)
- **[CVE-2026-26351](https://www.cve.org/CVERecord?id=CVE-2026-26351)** – Stored XSS via slug parameter in Theme to Components functionality (GetSimpleCMS-CE < 3.3.22)
- **[CVE-2026-22186](https://github.com/ome/bioformats/security/advisories/GHSA-x9vc-qh97-8gjp)** – XML External Entity (XXE) in Leica metadata parser (Bio-Formats ≤ 8.3.0)
- **[CVE-2026-7429](https://www.cve.org/CVERecord?id=CVE-2026-7429)** – Reflected Cross-Site Scripting via STL processing endpoint (SSCMS 7.4.0)
- **[CVE-2026-7435](https://www.cve.org/CVERecord?id=CVE-2026-7435)** – SQL Injection via `stl:sqlContent` queryString attribute (SSCMS 7.4.0)
### Public PoCs & Exploits

- **CVE-2025-9140** - SQL Injection PoC (Lingdang CRM 8.6.4.7)  
  https://www.exploit-db.com/exploits/52420

- **CVE-2025-52392** - Brute-force authentication PoC (Soosyze CMS 2.0)  
  https://www.exploit-db.com/exploits/52416

- **CVE-2025-10327** - Remote Command Execution (RPi-Jukebox-RFID 2.8.0)  
  https://www.exploit-db.com/exploits/52468

- **CVE-2025-10666** - Stack-based Buffer Overflow (DoS) PoC (D-Link DIR-825 Rev.B ≤ 2.10)  
  https://www.exploit-db.com/exploits/52469
  
- **CVE-2025-10370** - Stored Cross-Site Scripting (XSS) PoC (RPi-Jukebox-RFID 2.8.0)  
  https://www.exploit-db.com/exploits/52470
  
- **CVE-2024-23334** - Directory Traversal PoC (aiohttp ≤ 3.9.1)  
  https://www.exploit-db.com/exploits/52474

- **CVE-2025-24514 / CVE-2025-1974 / CVE-2025-1097 / CVE-2025-1098** - FD Injection to RCE (Ingress-NGINX Admission Controller v1.11.1)  
  https://www.exploit-db.com/exploits/52475

- **CVE-2025-32023** - Remote Code Execution via HyperLogLog overflow (Redis ≥ 8.0.0, < 8.0.3)  
  https://www.exploit-db.com/exploits/52477

- **CVE-2025-24054** - NTLM Hash Disclosure Spoofing (Windows 10 / 11)  
  https://www.exploit-db.com/exploits/52478
  
- **CVE-2023-4911** - Local Privilege Escalation (glibc “Looney Tunables” ≤ 2.38)  
  https://www.exploit-db.com/exploits/52479

- **CVE-2025-24054** - Spoofing Vulnerability (Windows 10.0.17763.7009)  
  https://www.exploit-db.com/exploits/52480
  
- **CVE-2025-4524** - Local File Inclusion (WordPress Madara)  
  https://www.exploit-db.com/exploits/52487

- **CVE-2025-34040** - Arbitrary File Upload leading to RCE (Zhiyuan OA)  
  https://www.exploit-db.com/exploits/52490

- **CVE-2025-4123** - Server-Side Request Forgery (Grafana 11.2.0–11.6.0)  
  https://www.exploit-db.com/exploits/52491




📄 Detailed technical analysis, advisories and additional PoCs are available on my **[blog](https://www.beafn28.es/#/research)**.


## 📬 Contact

[![Email](https://img.shields.io/badge/Email-beafn23@gmail.com-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:beafn23@gmail.com)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Beatriz%20Fresno%20Naumova-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/beatriz-fresno-naumova-3797b931b)
[![GitHub](https://img.shields.io/badge/GitHub-beafn28-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/beafn28)
[![Hack The Box](https://img.shields.io/badge/Hack_The_Box-beafn28-28a745?style=for-the-badge&logo=hackthebox&logoColor=white)](https://app.hackthebox.com/profile/2070042)
[![TryHackMe](https://img.shields.io/badge/TryHackMe-beafn28-ff6f00?style=for-the-badge&logo=tryhackme&logoColor=white)](https://tryhackme.com/p/beafn28)

## 📊 GitHub Stats

![](https://github-readme-stats.vercel.app/api?username=beafn28&theme=shadow_blue&hide_border=false&include_all_commits=false&count_private=false)  
![](https://github-readme-streak-stats.herokuapp.com/?user=beafn28&theme=shadow_blue&hide_border=false)  
![](https://github-readme-stats.vercel.app/api/top-langs/?username=beafn28&layout=compact&theme=shadow_blue&hide_border=false)



