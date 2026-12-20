<div align="center">

<img width="100%" src="https://capsule-render.vercel.app/api?type=rect&color=000000&height=150&section=header&text=beafn28&fontSize=84&fontColor=00ff88&fontAlign=50&fontAlignY=52&stroke=00ff88&strokeWidth=2" />

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=15&duration=2500&pause=800&color=00FF88&center=true&vCenter=true&width=520&height=28&lines=junior+pentester+%40+Advens;vulnerability+researcher;CVE+author+and+PoC+developer;CTF+player+and+machine+creator" alt="typing" />

</div>

<details>
<summary><code>$ whoami</code></summary>

<br>

```text
╔═[ beafn28@kali: ~ ]═════════════════════════════════════════════╗
║                                                                 ║
║   ┌──(beafn28@kali)-[~]                                         ║
║   └─$ whoami                                                    ║
║                                                                 ║
║   role        junior pentester @ Advens                         ║
║   studies     computer engineering, final year                  ║
║   focus       making the world safer by breaking things first   ║
║   research    19 CVEs | 13 PoCs on Exploit-DB | 2 VU# CERT/CC   ║
║   disclosures 32+ responsible disclosures                       ║
║   interest    exploiting, quantum, crypto, reversing, malware   ║
║   founder     QryptLab, a quantum learning platform             ║
║                                                                 ║
╚═════════════════════════════════════════════════════════════════╝
```

</details>

<details>
<summary><code>[01]</code>&nbsp; <b>CERT/CC notes</b></summary>

<br>

| id | target | links |
|----|--------|-------|
| VU#226679 | Microsoft WinRE bypasses UEFI/BIOS password enforcement (CVSS 7.5 HIGH, CISA-ADP) | [CVE-2026-116638](https://www.cve.org/CVERecord?id=CVE-2026-116638) / [advisory](https://kb.cert.org/vuls/id/226679) / [article](https://beafn28.es/articulos/winre-uefi-bypass) |
| VU#633103 | nopCommerce, session cookie not invalidated after logout | [CVE-2025-11699](https://kb.cert.org/vuls/id/633103) |

</details>

<details>
<summary><code>[02]</code>&nbsp; <b>19 CVEs</b></summary>

<br>

| cve | bug | target |
|-----|-----|--------|
| [CVE-2026-116638](https://www.cve.org/CVERecord?id=CVE-2026-116638) | UEFI password bypass via WinRE (7.5 HIGH) | Microsoft WinRE |
| [CVE-2026-53997](https://www.cve.org/CVERecord?id=CVE-2026-53997) | Account takeover, no rate limiting (7.4 HIGH) | Netherman / portaldelhermano.es |
| [CVE-2026-27742](https://www.cve.org/CVERecord?id=CVE-2026-27742) | Stored XSS in post content | Bludit <= 3.16.2 |
| [CVE-2026-27741](https://www.cve.org/CVERecord?id=CVE-2026-27741) | CSRF in plugin and theme management | Bludit <= 3.16.1 |
| [CVE-2026-26351](https://www.cve.org/CVERecord?id=CVE-2026-26351) | Stored XSS via slug parameter | GetSimpleCMS-CE < 3.3.22 |
| [CVE-2026-22186](https://github.com/ome/bioformats/security/advisories/GHSA-x9vc-qh97-8gjp) | XXE in Leica metadata parser | Bio-Formats <= 8.3.0 |
| [CVE-2026-7435](https://www.cve.org/CVERecord?id=CVE-2026-7435) | SQL injection via `stl:sqlContent` | SSCMS 7.4.0 |
| [CVE-2026-7429](https://www.cve.org/CVERecord?id=CVE-2026-7429) | Reflected XSS in STL endpoint | SSCMS 7.4.0 |
| [CVE-2025-71177](https://www.cve.org/CVERecord?id=CVE-2025-71177) | Stored XSS in package creation and search | LavaLite CMS <= 10.1.0 |
| [CVE-2025-71166](https://www.cve.org/CVERecord?id=CVE-2025-71166) | Reflected XSS in admin status messages | Typesetter CMS <= 5.1 |
| [CVE-2025-71165](https://www.cve.org/CVERecord?id=CVE-2025-71165) | Reflected XSS in admin Tools/Status | Typesetter CMS <= 5.1 |
| [CVE-2025-71164](https://www.cve.org/CVERecord?id=CVE-2025-71164) | Reflected XSS in editor component | Typesetter CMS <= 5.1 |
| [CVE-2025-15550](https://www.cve.org/CVERecord?id=CVE-2025-15550) | CSRF in GraphQL endpoint | birkir prime <= 0.4.0.beta.0 |
| [CVE-2025-15549](https://www.cve.org/CVERecord?id=CVE-2025-15549) | Stored XSS via SVG upload | FluentCMS <= 0.0.5 |
| [CVE-2025-64746](https://www.cve.org/CVERecord?id=CVE-2025-64746) | Improper permission handling | Directus |
| [CVE-2025-60427](https://nvd.nist.gov/vuln/detail/CVE-2025-60427) | Broken access control | LibreTime |
| [CVE-2025-52392](https://nvd.nist.gov/vuln/detail/CVE-2025-52392) | Brute-force login | Soosyze CMS |
| [CVE-2025-12630](https://www.cve.org/CVERecord?id=CVE-2025-12630) | Arbitrary option disclosure | WordPress plugin |
| [CVE-2025-11699](https://kb.cert.org/vuls/id/633103) | Session cookie reuse after logout | nopCommerce |

</details>

<details>
<summary><code>[03]</code>&nbsp; <b>Exploit-DB PoCs</b></summary>

<br>

| edb | cve | exploit |
|-----|-----|---------|
| [52420](https://www.exploit-db.com/exploits/52420) | CVE-2025-9140 | SQL injection, Lingdang CRM 8.6.4.7 |
| [52416](https://www.exploit-db.com/exploits/52416) | CVE-2025-52392 | Brute-force login, Soosyze CMS 2.0 |
| [52468](https://www.exploit-db.com/exploits/52468) | CVE-2025-10327 | Remote command execution, RPi-Jukebox-RFID 2.8.0 |
| [52469](https://www.exploit-db.com/exploits/52469) | CVE-2025-10666 | Stack overflow DoS, D-Link DIR-825 Rev.B <= 2.10 |
| [52470](https://www.exploit-db.com/exploits/52470) | CVE-2025-10370 | Stored XSS, RPi-Jukebox-RFID 2.8.0 |
| [52474](https://www.exploit-db.com/exploits/52474) | CVE-2024-23334 | Directory traversal, aiohttp <= 3.9.1 |
| [52475](https://www.exploit-db.com/exploits/52475) | CVE-2025-24514, 1974, 1097, 1098 | FD injection to RCE, Ingress-NGINX 1.11.1 |
| [52477](https://www.exploit-db.com/exploits/52477) | CVE-2025-32023 | RCE via HyperLogLog overflow, Redis 8.0.0 to 8.0.2 |
| [52478](https://www.exploit-db.com/exploits/52478) | CVE-2025-24054 | NTLM hash disclosure, Windows 10/11 |
| [52479](https://www.exploit-db.com/exploits/52479) | CVE-2023-4911 | Local privilege escalation, glibc Looney Tunables |
| [52480](https://www.exploit-db.com/exploits/52480) | CVE-2025-24054 | Spoofing, Windows 10.0.17763.7009 |
| [52487](https://www.exploit-db.com/exploits/52487) | CVE-2025-4524 | Local file inclusion, WordPress Madara |
| [52490](https://www.exploit-db.com/exploits/52490) | CVE-2025-34040 | File upload to RCE, Zhiyuan OA |
| [52491](https://www.exploit-db.com/exploits/52491) | CVE-2025-4123 | SSRF, Grafana 11.2.0 to 11.6.0 |

</details>

<details>
<summary><code>[04]</code>&nbsp; <b>QryptLab</b></summary>

<br>

Quantum learning platform built around quantum cryptography and post-quantum security. Complete educational modules, solve CTF-style challenges, simulate real quantum protocols like BB84 or Grover and compete in a global ranking.

[![qryptlab](https://img.shields.io/badge/qryptlab.com-00ff88?style=for-the-badge&labelColor=000000)](https://qryptlab.com)

</details>

<details>
<summary><code>[05]</code>&nbsp; <b>Communities</b></summary>

<br>

| community | role | what |
|-----------|------|------|
| [Hack The Box Salamanca](https://www.meetup.com/es-es/hack-the-box-meetup-salamanca-es/) | Ambassador | Hosting in-person sessions for the official HTB group: collaborative machine solving, technical talks and networking |
| PortSwigger Burp Champions | Burp Champion (since Jun. 2026) | Technical outreach, web and offensive security content, representation at cybersecurity events |
| INE Security | Ambassador (since Jan. 2026) | Technical outreach, content creation and writing for the platform newsletter ([10% discount](https://get.ine.com/qk30563t0zhl)) |
| INCIBE Cibercooperantes | Volunteer (since Sept. 2025) | Cybersecurity awareness talks on safe Internet use in schools, for young people and families |
| The Hacker Labs | Contributor (since Sept. 2024) | Writeups and virtual machines for CTF environments |

</details>

<details>
<summary><code>[06]</code>&nbsp; <b>Machines I built</b></summary>

<br>

```text
The Hacker Labs   Facultad, CryptoLabyrinth, Bancarrota, Requiem Cipher
DockerLabs        Elevator, Pequeñas Mentirosas
```

</details>

<details>
<summary><code>[07]</code>&nbsp; <b>Find me</b></summary>

<br>

[![blog](https://img.shields.io/badge/beafn28.es-00ff88?style=for-the-badge&labelColor=000000)](https://beafn28.es)
[![research](https://img.shields.io/badge/research-00ff88?style=for-the-badge&labelColor=000000)](https://beafn28.es/research)
[![meetup](https://img.shields.io/badge/HTB_Salamanca-9fef00?style=for-the-badge&logo=hackthebox&logoColor=9fef00&labelColor=000000)](https://www.meetup.com/es-es/hack-the-box-meetup-salamanca-es/)
[![linkedin](https://img.shields.io/badge/linkedin-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white&labelColor=000000)](https://www.linkedin.com/in/beatriz-fresno-naumova-3797b931b)
[![htb](https://img.shields.io/badge/hackthebox-9fef00?style=for-the-badge&logo=hackthebox&logoColor=9fef00&labelColor=000000)](https://app.hackthebox.com/profile/2070042)
[![thm](https://img.shields.io/badge/tryhackme-ff6f00?style=for-the-badge&logo=tryhackme&logoColor=ff6f00&labelColor=000000)](https://tryhackme.com/p/beafn28)

</details>

<details>
<summary><code>[08]</code>&nbsp; <b>Git stats</b></summary>

<br>

<img src="https://github-readme-stats.vercel.app/api?username=beafn28&show_icons=true&hide_border=true&bg_color=000000&title_color=00ff88&icon_color=00ff88&text_color=9affc8&ring_color=00ff88" />
<img src="https://github-readme-streak-stats.herokuapp.com/?user=beafn28&theme=dark&hide_border=true&background=000000&ring=00ff88&fire=00ff88&currStreakLabel=00ff88" />

</details>

<div align="center">
<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=00ff88&height=60&section=footer&fill=000000" />
</div>
