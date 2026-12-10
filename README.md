<p align="center">
  <img src="img/header.svg" alt="Banner: SOC Analyst in Training, with skills phishing analysis, email security, home lab, Linux and SIEM" width="100%">
</p>

### <div align="center">I'm Muhanned. I'm training to become a SOC analyst 🛡️ 🇬🇧</div>
<div align="center"><b>Aspiring SOC Analyst | Incident Triage | Incident Response | Threat Intelligence</b></div>
<br/>

I'm building a hands-on portfolio of SOC evidence, turning what I learn into real investigations, guides and reports, so I can move into a Security Operations Centre role. Every project is organised by the SOC skill it proves.

- 🎓 Training in SOC operations: SIEM, incident triage, incident response, ITSM and threat intelligence
- 🔎 Analysing real phishing emails: body red flags, SPF / DKIM / DMARC, relay hops, WHOIS and VirusTotal
- 🗺️ Mapping attacks to **MITRE ATT&CK** and the cyber kill chain
- 🚦 Triaging like a SOC: rating incidents **P1–P4** and writing **customer-facing analyst notes**
- 🚨 Following a full **incident response** process: contain, eradicate, recover and learn (PICERL / NIST)
- 🎮 Researching real attacks: the **Rockstar GTA VI breach**, **PS5 jailbreaks** and how console makers defend their platforms
- 🦈 Analysing **malware network traffic** in **Wireshark**: tracing an infection from a SIEM alert to the victim host and user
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
<img src="https://cdn.simpleicons.org/wireshark" title="Wireshark" alt="Wireshark" width="40" height="40"/>&nbsp;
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

Also: email header analysis (MXToolbox), SPF / DKIM / DMARC checks, WHOIS and IP reputation, IOC extraction, MITRE ATT&CK mapping (ATT&CK Navigator), the cyber kill chain, incident prioritisation (impact + urgency, P1–P4), incident response (PICERL, NIST SP 800-61), threat modelling, static code review, analyst notes, phishing / BEC / spoofing techniques.

# Projects

To make my projects easy to scan, here's what the icons in each title mean:
- 🟩 : hands-on project
- 🟥 : user guide / SOP
- 🟦 : video explainer
- 🟧 : report / article

- [Projects](#projects)
  - [🟩 Phishing email analysis: a fake casino offer, taken apart](#-phishing-email-analysis-a-fake-casino-offer-taken-apart)
  - [🟧 MITRE ATT&CK mapping of the phishing email](#-mitre-attck-mapping-of-the-phishing-email)
  - [🟥 Incident priority guide (P1–P4)](#-incident-priority-guide-p1p4)
  - [🟥 Analyst note: the phishing incident, written for a customer](#-analyst-note-the-phishing-incident-written-for-a-customer)
  - [🟥 Incident response SOP: the six stages, step by step](#-incident-response-sop-the-six-stages-step-by-step)
  - [🟩 Wireshark: tracing a malware infection in captured traffic](#-wireshark-tracing-a-malware-infection-in-captured-traffic)
  - [🟩 Home lab: a safe Ubuntu sandbox in VirtualBox](#-home-lab-a-safe-ubuntu-sandbox-in-virtualbox)
  - [🟧 Game and console security: the Rockstar breach, PS5 jailbreaks and Xbox Dev Mode](#-game-and-console-security-the-rockstar-breach-ps5-jailbreaks-and-xbox-dev-mode)
  - 🟩 Malware traffic analysis with Wireshark _(coming next)_

## [🟩 Phishing email analysis: a fake casino offer, taken apart](https://github.com/MuhannedF/soc-analyst-portfolio/tree/main/02-Incident-Triage/2.1-Project-Phishing-Email-Analysis)

A real phishing email pretending to be "Wildsino casino rewards", analysed end to end the way a SOC analyst would: 14-point body checklist, full header analysis, link reputation and a list of IOCs.

The email **failed SPF, DKIM and DMARC**. WHOIS showed the sending IP belongs to **Google**, not the Microsoft domain it claimed, and its only link was flagged by **9 of 93** security vendors. Microsoft's own filter scored it **SCL 8** (high-confidence spam). I also found a hidden **1×1 tracking pixel** and a marketing platform abused to send it.

<p align="center">
  <img src="img/phishing-mxtoolbox.png" alt="MXToolbox results showing DMARC, SPF and DKIM failures" width="49%">
  <img src="img/phishing-virustotal.png" alt="VirusTotal showing 9 of 93 vendors flagging the phishing domain" width="49%">
</p>

Done in an isolated VM with MXToolbox, spf-record.com, who.is and VirusTotal. You can read the [full write-up with 17 screenshots](https://github.com/MuhannedF/soc-analyst-portfolio/tree/main/02-Incident-Triage/2.1-Project-Phishing-Email-Analysis).

## [🟧 MITRE ATT&CK mapping of the phishing email](https://github.com/MuhannedF/soc-analyst-portfolio/blob/main/02-Incident-Triage/2.1-Project-Phishing-Email-Analysis/MITRE-ATTACK-Mapping.md)

Every finding from the phishing analysis mapped to MITRE ATT&CK: **10 techniques across 5 tactics**, each marked as confirmed or likely, with a heatmap built in the **ATT&CK Navigator**. It also shows where the attack sat on the **cyber kill chain**: stopped at **Delivery**, because the spam filter caught it and nobody clicked.

<p align="center">
  <img src="img/attack-navigator-heatmap.png" alt="ATT&CK Navigator heatmap of the phishing email's techniques" width="90%">
</p>

## [🟥 Incident priority guide (P1–P4)](https://github.com/MuhannedF/soc-analyst-portfolio/tree/main/02-Incident-Triage/2.2-Guide-Incident-Priority-P1-P4)

How a SOC decides how urgent an alert is: **Priority = Impact + Urgency**, a priority matrix, real examples for each level, example response targets, and when to raise or lower a rating as new facts come in.

## [🟥 Analyst note: the phishing incident, written for a customer](https://github.com/MuhannedF/soc-analyst-portfolio/tree/main/05-Customer-Relations/5.1-Analyst-Note-Phishing-Incident)

The same phishing investigation rewritten as the ticket note a customer would receive: summary first, source and target info, a **P4** rating with the reasoning, clear recommended actions and the IOCs.

## [🟥 Incident response SOP: the six stages, step by step](https://github.com/MuhannedF/soc-analyst-portfolio/tree/main/03-Incident-Response/3.1-SOP-Incident-Response)

What a SOC does once an incident is confirmed, as a checklist for each stage: **Preparation, Identification, Containment, Eradication, Recovery and Lessons Learned**, lined up against **NIST SP 800-61**. It includes the roles in a response team, a worked example (my phishing email, if the user had typed their password) and an incident record template.

## [🟩 Wireshark: tracing a malware infection in captured traffic](https://github.com/MuhannedF/soc-analyst-portfolio/tree/main/06-Networking-Fundamentals/6.2-Project-Wireshark-Malware-Traffic)

Given a packet capture from a machine infected with the **NetSupport Manager RAT**, I investigated it in Wireshark the way a SOC analyst would. Starting from a single SIEM alert (a C2 server on port 443), I pivoted to find the **infected host, its MAC address, host name, user account and the user's full name**, using display filters like `ip.addr`, `nbns` and `kerberos.CNameString`.

The final answer was hidden in **encrypted directory traffic**, so I pivoted to an unencrypted **SAMR** response and searched for the name as **wide (UTF-16) text** with a hex pattern. The write-up includes the full method, IOCs, an ATT&CK mapping and the real problems I had to solve. Done safely in an isolated VM, analysing a recording rather than running live malware.

<p align="center">
  <img src="img/wireshark-victim-ip.png" alt="Wireshark filtered on the C2 IP, revealing the infected internal host" width="90%">
</p>

## [🟩 Home lab: a safe Ubuntu sandbox in VirtualBox](https://github.com/MuhannedF/soc-analyst-portfolio/tree/main/06-Networking-Fundamentals/6.1-Project-Home-Lab-VirtualBox)

An Ubuntu 26.04 virtual machine used as a sandbox for handling malicious samples, with the shared clipboard and drag-and-drop turned off so nothing can leak to the host, and a clean snapshot to roll back to after every analysis.

## [🟧 Game and console security: the Rockstar breach, PS5 jailbreaks and Xbox Dev Mode](https://github.com/MuhannedF/soc-analyst-portfolio/tree/main/07-Threat-Intelligence/7.1-Report-Game-Console-Security)

A four-part research report. The **2022 Rockstar breach** that leaked GTA VI footage, analysed like a SOC incident: a timeline up to the November 2026 sentencing, the kill chain, an **ATT&CK mapping** and the alerts that could have caught it. A **PS5 jailbreak** explained as four broken security boundaries, each matched to a real attack technique. A **threat model and static code review** of ps5upload, the tool used to inject a GTA VI mod menu. And a comparison with **Xbox Developer Mode**, Microsoft's official, sandboxed alternative. No exploits were run: the report explains how attacks work, not how to do them.

# Evidence portfolio

All my work lives in **[soc-analyst-portfolio](https://github.com/MuhannedF/soc-analyst-portfolio)**, with each project filed under the SOC skill it proves (incident triage, incident response, customer relations, networking, threat intelligence and more as I build them). The [Evidence Portfolio Breakdown](https://github.com/MuhannedF/soc-analyst-portfolio/blob/main/SOC-Evidence-Portfolio-Breakdown.md) lists every piece of evidence and the roadmap of what's next.

# Learning

| Area | Status | Covers |
| --- | --- | --- |
| SOC analyst training | In progress | Security principles, MITRE ATT&CK and the kill chain, networking, email attacks, SOC operations, triage and incident response |
| CompTIA Security+ | Goal | Security fundamentals certification |

# Connect with me
<div align="center">
<a href="https://github.com/MuhannedF" target="_blank">
<img src="https://img.shields.io/badge/github-%2324292e.svg?&style=for-the-badge&logo=github&logoColor=white" alt="GitHub" />
</a>
<a href="https://www.linkedin.com/in/fakroun/" target="_blank">
<img src="https://img.shields.io/badge/linkedin-%230077B5.svg?&style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" />
</a>
<a href="https://github.com/MuhannedF/soc-analyst-portfolio" target="_blank">
<img src="https://img.shields.io/badge/portfolio-%230e4d4a.svg?&style=for-the-badge&logo=bookstack&logoColor=white" alt="Portfolio" />
</a>
</div>
<br/>

# Certifications

| Certification | Provider | Status |
| --- | --- | --- |
| CompTIA Security+ | CompTIA | 🎯 Working toward |
