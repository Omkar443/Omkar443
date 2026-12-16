# Omkar Sahni

**Independent security researcher · Firmware reverse engineer**

I reverse engineer firmware and Android apps, study web and API vulnerabilities, and build tools for security research. I founded [LeakHunterX](https://leakhunterx.com) to help teams find exposed credentials and review the evidence behind each finding.

![Pixel Night Shift. A courier delivers a firmware chip, an analyst probes a phone under a magnifying lamp, and an archivist files the results.](./assets/pixel-night-shift.svg)

### Selected work

- **[LeakHunterX Agent](https://github.com/Omkar443/leakhunterx-agent)** scans for exposed credentials locally and sends sanitized findings to a shared workspace. *Python · Release candidate*
- **[NYX](https://github.com/Omkar443/nyx)** helps researchers organize findings, evidence, and triage with AI assistance. *Python, React, Vite · Research project*
- **[ProbeRaptor](https://github.com/Omkar443/ProbeRaptor)** discovers subdomains and inventories services for authorized assessments. *Python*
- **[Kioptrix Level 1](https://github.com/Omkar443/Kioptrix-Level1-Writeup)** documents my approach to the Linux lab. *Linux · Write-up*

### Selected research

- **TP-Link Archer C7 v5** · Used Binwalk and ARM emulation in QEMU to study command handling and embedded key material. Submitted two findings for CVE review.
- **TikTok** · Validated a security finding, prepared a sanitized proof of concept, and reported it through coordinated disclosure.
- **Coinbase Wallet** · Evaluated Android accessibility protections around recovery-phrase screens across multiple devices. The program closed the report as out of scope. [Public case study](https://www.linkedin.com/posts/omkar-sahni-89b952324_bugbounty-cybersecurity-coinbase-activity-7369722726309183489-OUnG)

<details>
<summary><strong>How LeakHunterX works</strong></summary>

**Scan sources → Local Python agent → Sanitized evidence → Review workspace**

The agent acquires and scans local projects, authorized GitHub repositories, scoped websites, and assigned archive snapshots. It preserves where each finding came from and journals sanitized evidence before sending it to the workspace for validation, change review, and reporting.

[Agent architecture](https://github.com/Omkar443/leakhunterx-agent#architecture) · [Release history](https://github.com/Omkar443/leakhunterx-agent/releases)

</details>

<details>
<summary><strong>Research methods, tools, and background</strong></summary>

I trace how a system behaves, validate findings in a controlled environment, and prepare evidence for responsible disclosure. My work spans firmware, embedded devices, Android, web applications, APIs, and security automation.

- **Reverse engineering** · Binwalk, QEMU, JADX, assembly
- **Security research** · Burp Suite, MobSF, Nmap
- **Languages** · Python, C, Java, JavaScript
- **Application development** · FastAPI, React, Vite
- **Infrastructure and tooling** · Linux, Git, Docker, Redis

My background is in electrical and electronics engineering and industrial electrical work. I went on to study cybersecurity at Parul University, pursue independent research, and build LeakHunterX.

</details>

---

*Understand the system. Find the weakness. Build better.*

[LeakHunterX](https://leakhunterx.com) · [HackerOne](https://hackerone.com/omkar_sahni) · [LinkedIn](https://www.linkedin.com/in/omkar-sahni-89b952324) · [GitHub contributions](https://github.com/Omkar443?tab=overview#js-contribution-activity-description)
