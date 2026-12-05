<p align="center">
  <img src="img/header.svg" alt="Banner: SOC Analyst in Training, with skills phishing analysis, email security, home lab, Linux and SIEM" width="100%">
</p>

### <div align="center">I'm Muhanned. I'm training to become a SOC analyst 🛡️ 🇬🇧</div>

- 🎓 Studying the **SOC+** programme with Empirical Training (Cyber Hub): SIEM, incident triage, incident response, ITSM and threat intelligence
- 🔎 Analysing real phishing emails: body red flags, SPF / DKIM / DMARC, relay hops, WHOIS and VirusTotal
- 🧪 Running my own **home lab** in VirtualBox (Ubuntu sandbox) to handle malicious samples safely
- 📂 Building an **evidence portfolio** that shows what I can do, not just what I've read
- 🎯 Working toward **CompTIA Security+** and a first role in a Security Operations Centre

<br/>

# Skills
Hover over an icon to see its name.
<table><tr align="center"><td valign="top" width="33%">

### Security Analysis
<div align="center">
<img src="https://cdn.simpleicons.org/virustotal" title="VirusTotal" alt="VirusTotal" width="40" height="40"/>&nbsp;
<img src="https://cdn.simpleicons.org/wireshark" title="Wireshark (learning)" alt="Wireshark" width="40" height="40"/>&nbsp;
<img src="https://cdn.simpleicons.org/splunk/888888" title="Splunk (learning)" alt="Splunk" width="40" height="40"/>&nbsp;
<img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/azure/azure-original.svg" title="Microsoft Sentinel / Azure (learning)" alt="Azure" width="40" height="40"/>
</div>

</td><td valign="top" width="33%">

### Systems & Lab
<div align="center">
<img src="https://cdn.simpleicons.org/virtualbox" title="VirtualBox" alt="VirtualBox" width="40" height="40"/>&nbsp;
<img src="https://cdn.simpleicons.org/ubuntu" title="Ubuntu" alt="Ubuntu" width="40" height="40"/>&nbsp;
<img src="https://cdn.simpleicons.org/linux/FCC624" title="Linux" alt="Linux" width="40" height="40"/>&nbsp;
<img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/windows11/windows11-original.svg" title="Windows" alt="Windows" width="40" height="40"/>
</div>

</td><td valign="top" width="33%">

### Tools & Practice
<div align="center">
<img src="https://cdn.simpleicons.org/git" title="Git" alt="Git" width="40" height="40"/>&nbsp;
<img src="https://cdn.simpleicons.org/github/888888" title="GitHub" alt="GitHub" width="40" height="40"/>&nbsp;
<img src="https://cdn.simpleicons.org/tryhackme/888888" title="TryHackMe (planned)" alt="TryHackMe" width="40" height="40"/>&nbsp;
<img src="https://cdn.simpleicons.org/markdown/888888" title="Markdown (write-ups)" alt="Markdown" width="40" height="40"/>
</div>
</td></tr></table>

Also: email header analysis (MXToolbox), SPF / DKIM / DMARC checks, WHOIS and IP reputation, IOC extraction, the cyber kill chain, phishing / BEC / spoofing techniques.

# Projects

To make my projects easy to scan, here's what the icons in each title mean:
- 🟩 : hands-on project
- 🟥 : user guide / SOP
- 🟦 : video explainer
- 🟧 : report / article

- [Projects](#projects)
  - [🟩 Phishing email analysis: a fake casino offer, taken apart](#-phishing-email-analysis-a-fake-casino-offer-taken-apart)
  - [🟩 Home lab: a safe Ubuntu sandbox in VirtualBox](#-home-lab-a-safe-ubuntu-sandbox-in-virtualbox)
  - 🟩 SIEM home lab _(coming next)_

## [🟩 Phishing email analysis: a fake casino offer, taken apart](https://github.com/MuhannedF/cyber-security-studies/tree/main/02-Incident-Triage/2.1-Project-Phishing-Email-Analysis)

A real phishing email pretending to be "Wildsino casino rewards", analysed end to end the way a SOC analyst would: 14-point body checklist, full header analysis, link reputation and a list of IOCs.

The email **failed SPF, DKIM and DMARC**. WHOIS showed the sending IP belongs to **Google**, not the Microsoft domain it claimed, and its only link was flagged by **9 of 93** security vendors. Microsoft's own filter scored it **SCL 8** (high-confidence spam). I also found a hidden **1×1 tracking pixel** and a marketing platform abused to send it.

<p align="center">
  <img src="img/phishing-mxtoolbox.png" alt="MXToolbox results showing DMARC, SPF and DKIM failures" width="49%">
  <img src="img/phishing-virustotal.png" alt="VirusTotal showing 9 of 93 vendors flagging the phishing domain" width="49%">
</p>

Done in an isolated VM with MXToolbox, spf-record.com, who.is and VirusTotal. You can read the [full write-up with 17 screenshots](https://github.com/MuhannedF/cyber-security-studies/tree/main/02-Incident-Triage/2.1-Project-Phishing-Email-Analysis).

## [🟩 Home lab: a safe Ubuntu sandbox in VirtualBox](https://github.com/MuhannedF/cyber-security-studies/tree/main/06-Networking-Fundamentals/6.1-Project-Home-Lab-VirtualBox)

An Ubuntu 26.04 virtual machine used as a sandbox for handling malicious samples, with the shared clipboard and drag-and-drop turned off so nothing can leak to the host, and a clean snapshot to roll back to after every analysis.

# Evidence portfolio

All my work lives in **[cyber-security-studies](https://github.com/MuhannedF/cyber-security-studies)**, organised into numbered SOC skill categories (SIEM, incident triage, incident response, ITSM, customer relations, networking, threat hunting, managed security services). The [Evidence Portfolio Breakdown](https://github.com/MuhannedF/cyber-security-studies/blob/main/SOC-Evidence-Portfolio-Breakdown.md) lists every piece of evidence and its status.

# Learning

| Programme | Provider | Covers |
| --- | --- | --- |
| SOC+ (in progress) | Empirical Training, Cyber Hub | Evidence portfolios, cyber attacks and the kill chain, email attacks and detection, SIEM, incident triage and response |
| CompTIA Security+ (goal) | CompTIA | Security fundamentals certification |

# Connect with me
<div align="center">
<a href="https://github.com/MuhannedF" target="_blank">
<img src="https://img.shields.io/badge/github-%2324292e.svg?&style=for-the-badge&logo=github&logoColor=white" alt="GitHub" />
</a>
<a href="https://github.com/MuhannedF/cyber-security-studies" target="_blank">
<img src="https://img.shields.io/badge/portfolio-%230e4d4a.svg?&style=for-the-badge&logo=bookstack&logoColor=white" alt="Portfolio" />
</a>
</div>
<br/>

# Certifications

| Certification | Provider | Status |
| --- | --- | --- |
| CompTIA Security+ | CompTIA | 🎯 Working toward |
