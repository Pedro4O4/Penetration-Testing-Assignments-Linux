# 🛡️ Ethical Hacking & Penetration Testing Portfolio

> **German International University — Faculty of Informatics and Computer Science**
> **Course:** Ethical Hacking and Penetration Testing — Spring 2026
> **Student:** Ebram Nageh — `13006318`

---

## ⚠️ Legal & Ethical Disclaimer

This repository documents **authorized academic lab work only**. Every technique, tool, screenshot, and finding belongs to one of the controlled environments assigned by the course: intentionally vulnerable virtual machines, VulnHub-style targets, Metasploitable 2, and TryHackMe Attacktive Directory.

No activity described here should be reused against systems without explicit written authorization. Where the coursework includes anti-forensics or "covering tracks," it is treated strictly as a **lab-only defensive learning exercise** to understand attacker behavior and improve detection, logging, and incident response.

---

## 📋 Executive Summary

This portfolio follows the full ethical hacking workflow — from early reconnaissance to final reporting. The assignments collectively build a professional penetration testing pipeline:

| Phase | Description |
|-------|-------------|
| **Scanning & Enumeration** | Discover hosts, ports, services, directories, exposed parameters, and credentials |
| **Vulnerability Analysis** | Identify weak services, misconfigurations, exposed applications, and risky defaults |
| **Exploitation** | Demonstrate controlled initial access using both automated and manual techniques |
| **Privilege Escalation** | Move from low-privilege access to root using Linux misconfigurations (SUID, cron) |
| **Post-Exploitation** | Document access level, attack path, outputs, and screenshots |
| **Active Directory Assessment** | Enumerate a Windows domain, analyze SMB/Kerberos exposure, and escalate privileges |
| **Professional Reporting** | Convert technical findings into executive summaries, risk ratings, and remediation |

---

## 📁 Repository Structure

```text
.
├── README.md
├── .gitignore
│
├── assignment-02-jangow-enumeration/
│   ├── report.pdf                         # Network scanning + web enumeration
│   └── screenshots/
│
├── assignment-03-blue-exploitation/
│   ├── report.pdf                         # Automated + manual exploitation
│   └── screenshots/
│
├── assignment-04-kevgir-msfvenom/
│   ├── report.pdf                         # Payload generation + initial access
│   └── screenshots/
│
├── assignment-06-escalate-linux-suid/
│   ├── report.pdf                         # SUID-based privilege escalation
│   └── screenshots/
│
├── assignment-07-escalate-linux-crontab/
│   ├── report.pdf                         # Crontab privesc + log analysis
│   └── screenshots/
│
├── assignment-08-metasploitable-reporting/
│   ├── report.pdf                         # Professional pentest report
│   └── screenshots/
│
└── assignment-09-attacktive-directory/
    ├── report.pdf                         # Active Directory enumeration & attacks
    └── screenshots/
```

---

## 🗺️ Portfolio Coverage Matrix

| Assignment | Target / Environment | Main Theme | Key Deliverables |
|------------|----------------------|------------|------------------|
| **02** | `JANGOW: 1.0.1` (VirtualBox) | Network scanning + web enumeration | Methodology, dead ends, credential discovery, proof of login |
| **03** | `Blue` vulnerable machine | Automated + manual exploitation | Vulnerability ID, automated & manual exploit, session proof |
| **04** | `Kevgir` vulnerable VM | Payload generation + initial access | Multi-service enumeration, MSFVenom payload, exploitation |
| **06** | `Escalate Linux` | SUID privilege escalation | Enumeration → exploitation → SUID privesc chain |
| **07** | `Escalate Linux: 1` | Crontab privesc + log analysis | Cron-based escalation, lab-only track-covering exercise |
| **08** | `Metasploitable 2` | Professional pentest reporting | Full report: summary, findings, remediation, vuln matrix |
| **09** | TryHackMe `Attacktive Directory` | Active Directory attacks | Kerberos attacks, flags, mitigations, command explanations |

> **Note:** Assignments 1 and 5 are not included in this repository.

---

## 🎯 Target Environments

### JANGOW: 1.0.1 — Assignment 02

| | |
|---|---|
| **Platform** | VirtualBox vulnerable VM |
| **Objective** | Scanning, service discovery, web enumeration, credential discovery |
| **Scope** | No privilege escalation or root shell required |

**Key takeaways:** Start with manual browsing before automated scanning. Track dead ends — not only successful paths. Prove login with discovered credentials.

---

### Blue — Assignment 03

| | |
|---|---|
| **Platform** | Vulnerable Windows machine |
| **Objective** | Exploitation using both automated and manual methods |
| **Scope** | Information gathering → vulnerability ID → exploitation → session proof |

**Key takeaways:** Automated exploitation proves efficiency; manual exploitation proves comprehension. A strong report explains the vulnerability, the exploit logic, and the difference between framework-assisted and manual execution.

---

### Kevgir — Assignment 04

| | |
|---|---|
| **Platform** | VirtualBox multi-service vulnerable VM |
| **Objective** | Multi-service exploitation and MSFVenom payload generation |
| **Attack surface** | Brute-force, web apps, Redis, Tomcat, Jenkins, CMS, misconfigs |

**Key takeaways:** Prioritize services, map vulnerabilities to exposed components, and demonstrate controlled initial access using a generated payload.

---

### Escalate Linux — Assignments 06 & 07

| | |
|---|---|
| **Platform** | VirtualBox Linux privilege escalation lab |
| **Assignment 06** | SUID misconfiguration exploitation |
| **Assignment 07** | Crontab-based privilege escalation + forensic log analysis |

**Key takeaways:** Compromise doesn't end at initial access. Show the privilege boundary, the misconfiguration, the escalation logic, and the final privilege level.

---

### Metasploitable 2 — Assignment 08

| | |
|---|---|
| **Platform** | Intentionally vulnerable Linux VM |
| **Objective** | End-to-end professional penetration testing report |
| **Required sections** | Testing summary, findings, recommendations, evidence, vuln matrix |

**Key takeaways:** This assignment is less about proving the VM is vulnerable and more about proving you can **communicate risk** in a client-facing report.

---

### TryHackMe Attacktive Directory — Assignment 09

| | |
|---|---|
| **Platform** | TryHackMe room (OpenVPN / AttackBox) |
| **Objective** | Active Directory enumeration and attack chain |
| **Focus** | SMB, Kerberos, credential discovery, privilege escalation, flags |

**Key takeaways:** AD attacks are relational — users, services, passwords, tickets, shares, and permissions form a graph. Each discovery unlocks the next stage.

---

## 🛠️ Tools & Techniques

### Core Platform

| Tool | Role |
|------|------|
| **Kali Linux** | Primary attacker workstation |
| **VirtualBox** | Hosting vulnerable VMs locally |
| **TryHackMe** | Cloud-based AD lab environment |

### Scanning & Enumeration

| Tool | Purpose |
|------|---------|
| **Nmap** | Host/port discovery, service detection, NSE scripts |
| **Dirb / Gobuster** | Web directory and file brute-forcing |
| **Nikto** | Web vulnerability scanning and triage |
| **Burp Suite** | Request interception and payload manipulation |

### Exploitation

| Tool | Purpose |
|------|---------|
| **Metasploit** | Automated exploit framework and session handling |
| **MSFVenom** | Custom payload generation |
| **Manual techniques** | Reproducing attacks without framework automation |

### Privilege Escalation

| Technique | Vector |
|-----------|--------|
| **SUID abuse** | Misconfigured setuid binaries |
| **Crontab hijack** | Writable scheduled task scripts |
| **Log analysis** | Forensic awareness (lab-only) |

### Active Directory

| Technique | Vector |
|-----------|--------|
| **SMB enumeration** | Share and user discovery |
| **Kerberos attacks** | Hash/ticket extraction |
| **Password attacks** | Credential validation |

---

## 📝 Evidence Standard

Every lab report in this portfolio follows this evidence model:

| Element | Standard |
|---------|----------|
| **Screenshot** | Full-screen, uncropped, readable |
| **Command** | Exact command or action used |
| **Output** | Relevant output — not only the success line |
| **Interpretation** | What the output means |
| **Decision** | Why the result matters and what it led to next |
| **Dead Ends** | Failed paths and why they were abandoned |
| **Mitigation** | Realistic remediation for each finding |

---

## 📊 Reporting Model

Each technical finding follows this structure:

```
Finding Title:          ───  Clear, descriptive name
Risk Rating:            ───  Critical / High / Medium / Low / Informational
Affected System:        ───  Target host, service, or component
Description:            ───  What was found and why it matters
Evidence:               ───  Screenshots, commands, outputs
Tools Used:             ───  Specific tools and versions
Attack Path:            ───  Step-by-step exploitation chain
Impact:                 ───  Business or security consequence
Remediation:            ───  Specific fix + prevention strategy
References:             ───  CVEs, vendor advisories, documentation
```

---

## 🔄 Professional Methodology

```
┌─────────────────────────┐
│   Scope Confirmation    │
└───────────┬─────────────┘
            ▼
┌─────────────────────────┐
│   Host / Service        │
│   Discovery             │
└───────────┬─────────────┘
            ▼
┌─────────────────────────┐
│   Manual Enumeration    │
└───────────┬─────────────┘
            ▼
┌─────────────────────────┐
│   Automated Enumeration │
└───────────┬─────────────┘
            ▼
┌─────────────────────────┐
│   Vulnerability         │
│   Analysis              │
└───────────┬─────────────┘
            ▼
┌─────────────────────────┐
│   Exploit Validation    │
└───────────┬─────────────┘
            ▼
┌─────────────────────────┐
│   Privilege Escalation  │
└───────────┬─────────────┘
            ▼
┌─────────────────────────┐
│   Post-Exploitation     │
│   Evidence Collection   │
└───────────┬─────────────┘
            ▼
┌─────────────────────────┐
│   Mitigation Mapping    │
└───────────┬─────────────┘
            ▼
┌─────────────────────────┐
│   Executive + Technical │
│   Reporting             │
└─────────────────────────┘
```

---

## 🏆 Key Skills Demonstrated

- Network scanning and service discovery
- Web directory enumeration and parameter fuzzing
- Request interception and URL encoding awareness
- Manual vs. automated exploitation comparison
- Custom payload generation with MSFVenom
- Linux privilege escalation (SUID, cron misconfigurations)
- Active Directory enumeration and Kerberos attack chains
- Screenshot-based evidence collection and documentation
- Professional vulnerability reporting and risk communication
- Remediation and mitigation recommendation writing

---

## 💡 What Makes This Portfolio Professional

This portfolio is organized around a real pentest logic chain:

> **Asset → Exposure → Weakness → Exploitability → Impact → Evidence → Remediation**

It separates three things that beginners often mix:

| Layer | What it answers |
|-------|----------------|
| **Tool output** | What did the scanner or framework say? |
| **Technical interpretation** | What does the result actually mean? |
| **Risk communication** | Why should the client or system owner care? |

---

## 👤 Author

| | |
|---|---|
| **Name** | Ebram Nageh |
| **Student ID** | 13006318 |
| **Course** | Ethical Hacking and Penetration Testing — Spring 2026 |
| **Institution** | German International University — Faculty of Informatics and Computer Science |

---

<p align="center">
<em>This repository is for academic, educational, and authorized security training only.<br>
The content must not be used for unauthorized access, disruption, evasion, data theft, or harm.<br>
All testing remains inside the explicit scope defined by the course and the lab platforms.</em>
</p>
