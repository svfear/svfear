<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <img src="assets/banner-light.svg" width="100%" alt="Ahmed Mahmoud, Offensive Security Engineer in Alexandria, Egypt: web applications, networks and Active Directory">
</picture>

I test the way an attacker would, prove which findings are actually exploitable, and write the path up so a team can fix it.

[Portfolio](https://svfear.github.io/cyberseeker/) · [Write-ups](https://svfear.github.io/cyberseeker/writeups.html) · [CV](https://svfear.github.io/cyberseeker/resume.pdf) · [Hack The Box](https://profile.hackthebox.com/profile/019c50c2-1b66-726c-9c02-517ea6343702) · [LinkedIn](https://www.linkedin.com/in/ahmed-mahmoud-svfear4036742bb/) · [Email](mailto:ahmedmahmou5577@gmail.com)

---

**Currently** Associate, TrazTech (contract), in the offensive security practice since December 2026: web, network and Active Directory testing under defined scopes. Before that, an offensive security internship at ExploitUs and a GRC internship at Vosyn AI.

**Open to** penetration testing and offensive security roles.

## Proof, not adjectives

Each line below is a link to the thing itself, and lab work is labelled as lab work.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/strip-dark.svg">
  <img src="assets/strip-light.svg" width="100%" alt="28 Hextree Android labs, 18 Hack The Box machines at Master rank, NetProbe released on PyPI">
</picture>

- **[NetProbe](https://github.com/svfear/NetProbe)**, an async port scanner on PyPI: `pip install netprobe-scanner`. TCP connect, SYN and UDP scans, four-stage service detection, TLS inspection, adaptive timeouts, four report formats, tests in CI, and a benchmark that says where it loses to nmap. Written to find out what happens between the probe and the verdict.
- **[Administrator](https://svfear.github.io/cyberseeker/administrator-htb-writeup.html)**, an HTB medium Windows machine: ACL abuse to DCSync, an offline-cracked password vault, a targeted kerberoast, and one supplied user taken to full domain compromise, command log kept.
- **Android, 28 Hextree labs in two write-ups**: [reverse engineering, 11 labs](https://svfear.github.io/cyberseeker/hextree-android-reverse-engineering.html) (hidden activities, an API key and a JNI library) and [the intent attack surface, 17 labs](https://svfear.github.io/cyberseeker/intent-attack-surface-writeup.html): exported components, implicit intents and PendingIntents, each proved against the decompiled code that decides it, including four places my own notes were wrong.
- **[web-pentest-methodology](https://github.com/svfear/web-pentest-methodology)**, the checklist I work from, and the [six-step method](https://svfear.github.io/cyberseeker/web-pen-methedology.html) behind the write-ups: scope, enumeration, surface analysis, validation, reporting, retesting.

## Write-ups

Lab work, labelled as lab work. Each one keeps the findings table, the command log, the attempts that failed and what I took away.

- **[SmartHire](https://svfear.github.io/cyberseeker/smarthire-htb-writeup.html)**, HTB medium Linux: vhost discovery, default MLflow credentials, CVE-2024-37054, a sudo misconfiguration.
- **[Variatype](https://svfear.github.io/cyberseeker/variatype-htb-writeup.html)**, HTB medium Linux: exposed git history, a ZIP filename injection, a sudo script.
- **[Cat](https://svfear.github.io/cyberseeker/cat-htb-writeup.html)**, HTB medium Linux: exposed `.git`, SQLite injection, stored XSS in a local Gitea.
- **[Footprinting, hard](https://svfear.github.io/cyberseeker/htb-footprinting-lab-hard.html)**, HTB Academy: SNMP to IMAP to SSH to the database.

[All write-ups](https://svfear.github.io/cyberseeker/writeups.html)

## Credentials

Hack The Box **Master rank, level 61**, 18 machines ([profile](https://profile.hackthebox.com/profile/019c50c2-1b66-726c-9c02-517ea6343702)). Completed the HTB Academy **CPTS** and **CWES** paths ([CPTS badge](https://academy.hackthebox.com/achievement/badge/2edb4795-49fc-11f1-82d1-bea50ffe6cb4), [CWES path](https://academy.hackthebox.com/preview/certifications/htb-certified-web-exploitation-specialist)). Neither exam sat yet, so neither is a certification. HTB modules: [Active Directory Enumeration & Attacks](https://academy.hackthebox.com/achievement/badge/a4d42e8c-45f6-11f1-9254-bea50ffe6cb4), [Attacking Enterprise Networks](https://academy.hackthebox.com/achievement/badge/2ecff830-49fc-11f1-82d1-bea50ffe6cb4), [Attacking Common Applications](https://academy.hackthebox.com/achievement/badge/d0cf4ec1-49e7-11f1-82d1-bea50ffe6cb4), [Android Fundamentals](https://academy.hackthebox.com/achievement/badge/e5cb67c8-f822-11f1-8591-0affe7dfeb45).

## Tools

- **Web and API** Burp Suite, ffuf, Feroxbuster, Gobuster, Subfinder, httpx, Amass, Katana, Arjun, SQLMap, Nuclei, WPScan, git-dumper
- **Network and AD** Nmap, NetExec, Impacket, BloodHound, PowerView, Evil-WinRM, smbclient, snmpwalk, Wireshark, Hashcat, John, Hydra
- **Android** JADX, APKTool, MobSF, ADB
- **Reporting** Python, Bash, PowerShell; Obsidian to capture, SysReptor for the deliverable

## Contact

[ahmedmahmou5577@gmail.com](mailto:ahmedmahmou5577@gmail.com) · [Portfolio](https://svfear.github.io/cyberseeker/) · [CV](https://svfear.github.io/cyberseeker/resume.pdf)

If your team is hiring, or an engagement needs another pair of hands, I would like to hear from you.
