# Omkar Sahni

**Independent security researcher · Firmware reverse engineer · Founder of [LeakHunterX](https://leakhunterx.com)**

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/profile-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./assets/profile-light.svg">
  <img src="./assets/profile-light.svg" alt="Understanding systems. Finding weaknesses. Building better security.">
</picture>

## About

I reverse engineer firmware and Android apps, research vulnerabilities in web applications, APIs, and embedded devices, and build tools to make that work repeatable. I start by tracing how a system behaves, validate findings in a controlled environment, and prepare evidence for responsible disclosure.

## Selected research

### TP-Link Archer C7 v5

I unpacked and reverse engineered router firmware, using Binwalk and ARM emulation in QEMU to investigate command handling and embedded key material. I submitted two findings for CVE review.

### TikTok

I investigated and validated a security finding, prepared a sanitized proof of concept, and reported it through coordinated disclosure.

### Coinbase Wallet

I studied Android accessibility boundaries around recovery-phrase screens and evaluated the app's mitigation across multiple devices. The program closed the report as out of scope. [Public case study](https://www.linkedin.com/posts/omkar-sahni-89b952324_bugbounty-cybersecurity-coinbase-activity-7369722726309183489-OUnG)

## Building LeakHunterX

LeakHunterX helps security teams find and review exposed credentials with a local scanning agent and a shared review workspace. The Python agent scans local projects, authorized GitHub repositories, scoped websites, and assigned archive snapshots. Acquisition and detection run on the agent. It records source provenance and journals sanitized evidence before sending it to the workspace for validation, change review, and reporting.

```mermaid
flowchart LR
    sources["Scan sources"] --> agent["Local Python agent"]
    agent -->|Sanitized evidence| workspace["Review workspace"]
```

The open-source agent is at the release-candidate stage. [Product](https://leakhunterx.com) · [Agent architecture](https://github.com/Omkar443/leakhunterx-agent#architecture) · [Releases](https://github.com/Omkar443/leakhunterx-agent/releases)

## Featured projects

- **[LeakHunterX Agent](https://github.com/Omkar443/leakhunterx-agent)** · Python · Release candidate<br>
  Local acquisition and detection runtime for secret scanning and evidence delivery.
- **[NYX](https://github.com/Omkar443/nyx)** · Python, React, Vite · Research project<br>
  AI-assisted security research workspace for organizing findings, triage, and evidence.
- **[ProbeRaptor](https://github.com/Omkar443/ProbeRaptor)** · Python · Open source<br>
  Modular reconnaissance framework for subdomain discovery, service inventory, and reporting.
- **[Kioptrix Level 1](https://github.com/Omkar443/Kioptrix-Level1-Writeup)** · Linux, Markdown · Lab write-up<br>
  A technical walkthrough of the Kioptrix Level 1 challenge.

## Technical stack

- **Reverse engineering** · Binwalk, QEMU, JADX, assembly
- **Security research** · Burp Suite, MobSF, Nmap
- **Languages** · Python, C, Java, JavaScript
- **Application development** · FastAPI, React, Vite
- **Infrastructure and tooling** · Linux, Git, Docker, Redis

## Journey

- **Electrical and electronics engineering** · Academic foundation followed by work in industrial electrical engineering.
- **Cybersecurity at Parul University** · B.Tech studies with hands-on work in application security and programming.
- **Independent research and product development** · Firmware and Android research, responsible disclosure, and founding LeakHunterX.

## GitHub activity

[Contribution graph](https://github.com/Omkar443?tab=overview#js-contribution-activity-description) · [Public repositories](https://github.com/Omkar443?tab=repositories)

## Contact

[HackerOne](https://hackerone.com/omkar_sahni) · [LinkedIn](https://www.linkedin.com/in/omkar-sahni-89b952324) · [LeakHunterX](https://leakhunterx.com)

> Break assumptions. Understand the system. Build better.
