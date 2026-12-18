# 🛡️ OffSec Knowledge Base

> A personal knowledge base for learning, practicing, and documenting offensive security.

This repository contains my notes, methodologies, labs, tools, commands, lessons learned, and references as I build my offensive security knowledge.

The goal isn't to collect commands—it's to understand **why techniques work, when to use them, how to recognize them, and how to document the results**.

---

## 🎯 Objectives

* Build a strong foundation in offensive security
* Develop a structured methodology for security assessments
* Document lessons learned from labs and CTFs
* Build familiarity with common security tools
* Practice enumeration, exploitation, privilege escalation, and post-exploitation
* Improve technical note-taking and reporting
* Create a searchable reference I can return to during future assessments

---

## 🗂️ Knowledge Base

```text
offsec-knowledge/
│
├── README.md
│
├── 00-FOUNDATIONS/
│   ├── Networking/
│   │   ├── TCP-IP.md
│   │   ├── DNS.md
│   │   ├── HTTP-HTTPS.md
│   │   ├── Ports-Protocols.md
│   │   └── Subnetting.md
│   │
│   ├── Linux/
│   ├── Windows/
│   ├── Active-Directory/
│   └── Security-Fundamentals/
│
├── 01-METHODOLOGY/
│   ├── Reconnaissance/
│   │   ├── Passive-Recon.md
│   │   └── Active-Recon.md
│   ├── Enumeration/
│   ├── Vulnerability-Assessment/
│   ├── Exploitation/
│   ├── Post-Exploitation/
│   ├── Privilege-Escalation/
│   ├── Lateral-Movement/
│   └── Reporting/
│
├── 02-ATTACKS-AND-EXPLOITS/
│   ├── Web-Application/
│   │   ├── SQL-Injection/
│   │   ├── Cross-Site-Scripting/
│   │   ├── CSRF/
│   │   ├── SSRF/
│   │   ├── IDOR/
│   │   ├── Authentication-Bypass/
│   │   ├── File-Upload/
│   │   ├── Path-Traversal/
│   │   └── XXE/
│   │
│   ├── Network/
│   │   ├── MITM/
│   │   ├── ARP-Spoofing/
│   │   ├── DNS-Spoofing/
│   │   ├── VLAN-Hopping/
│   │   └── Network-Sniffing/
│   │
│   ├── Active-Directory/
│   │   ├── Kerberoasting/
│   │   ├── AS-REP-Roasting/
│   │   ├── Pass-The-Hash/
│   │   ├── NTLM-Relay/
│   │   ├── ACL-Abuse/
│   │   └── Delegation-Misconfiguration/
│   │
│   ├── Password-Attacks/
│   │   ├── Brute-Force/
│   │   ├── Password-Spraying/
│   │   ├── Credential-Stuffing/
│   │   └── Hash-Cracking/
│   │
│   ├── Wireless/
│   ├── Cloud/
│   ├── Mobile/
│   └── Social-Engineering/
│
├── 03-TOOLS-AND-COMMANDS/
│   ├── Nmap/
│   ├── Burp-Suite/
│   ├── Metasploit/
│   ├── Wireshark/
│   ├── BloodHound/
│   ├── Impacket/
│   ├── NetExec/
│   ├── Gobuster/
│   ├── FFUF/
│   ├── SQLMap/
│   ├── Hydra/
│   └── Hashcat/
│
├── 04-ENUMERATION-CHEATSHEETS/
│   ├── Network-Enumeration.md
│   ├── Web-Enumeration.md
│   ├── SMB-Enumeration.md
│   ├── LDAP-Enumeration.md
│   ├── DNS-Enumeration.md
│   ├── Linux-Enumeration.md
│   ├── Windows-Enumeration.md
│   └── Active-Directory-Enumeration.md
│
├── 05-PRIVILEGE-ESCALATION/
│   ├── Linux/
│   │   ├── SUID-SGUID.md
│   │   ├── Sudo-Misconfigurations.md
│   │   ├── Cron-Jobs.md
│   │   └── Kernel-Exploits.md
│   │
│   └── Windows/
│       ├── Service-Misconfigurations.md
│       ├── Unquoted-Service-Paths.md
│       ├── Token-Privileges.md
│       └── Scheduled-Tasks.md
│
├── 06-LABS-AND-WALKTHROUGHS/
│   ├── TryHackMe/
│   ├── HackTheBox/
│   ├── PortSwigger/
│   ├── VulnHub/
│   └── Custom-Labs/
│
├── 07-REAL-WORLD-CASE-STUDIES/
│   ├── CVE-Analysis/
│   ├── Breach-Analysis/
│   ├── Exploit-Analysis/
│   └── Attack-Chain-Examples/
│
├── 08-REPORTING-AND-REFERENCES/
│   ├── Finding-Templates/
│   ├── Report-Templates/
│   ├── CVSS/
│   ├── OWASP/
│   ├── MITRE-ATTACK/
│   └── Remediation-Guides/
│
├── 09-SCRIPTS-AND-AUTOMATION/
│   ├── Python/
│   ├── Bash/
│   ├── PowerShell/
│   └── Custom-Tools/
│
└── 10-RESOURCES/
    ├── Websites.md
    ├── Books.md
    ├── Courses.md
    ├── Certifications.md
    └── Cheat-Sheets.md
```

---

## 🧭 Methodology

My general approach to an assessment:

```text
1. Reconnaissance
       ↓
2. Enumeration
       ↓
3. Attack Surface Mapping
       ↓
4. Vulnerability Identification
       ↓
5. Exploitation
       ↓
6. Privilege Escalation
       ↓
7. Post-Exploitation
       ↓
8. Documentation & Reporting


Projects/
└── Target
    ├── EPT
    │   ├── evidence
    │   │   ├── credentials
    │   │   ├── data
    │   │   └── screenshots
    │   ├── logs
    │   ├── scans
    │   ├── scope
    │   └── tools
    └── IPT
        ├── evidence
        │   ├── credentials
        │   ├── data
        │   └── screenshots
        ├── logs
        ├── scans
        ├── scope
        └── tools
```

The exact workflow will vary depending on the target and assessment.

---

## 📚 Current Learning

### Foundations

* [ ] Networking fundamentals
* [ ] TCP/IP
* [ ] DNS
* [ ] HTTP/HTTPS
* [ ] Linux fundamentals
* [ ] Windows fundamentals
* [ ] Authentication & authorization

### Reconnaissance & Enumeration

* [ ] Passive reconnaissance
* [ ] Active reconnaissance
* [ ] Port/service enumeration
* [ ] Web enumeration
* [ ] OSINT
* [ ] Attack surface mapping

### Web Security

* [ ] HTTP fundamentals
* [ ] Authentication
* [ ] Authorization / access control
* [ ] SQL injection
* [ ] Cross-site scripting
* [ ] Server-side request forgery
* [ ] File upload vulnerabilities
* [ ] Command injection
* [ ] API security

### Privilege Escalation

* [ ] Linux privilege escalation
* [ ] Windows privilege escalation
* [ ] Service misconfigurations
* [ ] Credential discovery
* [ ] Scheduled tasks / jobs
* [ ] Permissions and access controls

### Active Directory

* [ ] AD fundamentals
* [ ] LDAP
* [ ] Kerberos
* [ ] Domain enumeration
* [ ] Privilege relationships
* [ ] Common AD attack paths

### Reporting

* [ ] Finding descriptions
* [ ] Evidence collection
* [ ] Risk assessment
* [ ] Remediation recommendations
* [ ] Professional security reports

---

## 🔧 Tools

Tool-specific notes are organized under [`tools/`](tools/).

| Category          | Tools                        |
| ----------------- | ---------------------------- |
| Recon             | Nmap, DNS tools, OSINT tools |
| Web               | Burp Suite, ffuf             |
| Exploitation      | Metasploit, custom scripts   |
| Windows / AD      | Impacket, BloodHound         |
| Password Auditing | Hashcat, John the Ripper     |
| Network           | Wireshark, tcpdump           |
| General           | tmux, Git, Python            |

The purpose of the tool notes is to document **capabilities, use cases, syntax, and lessons learned**, rather than simply maintain a list of commands.

---

## 🧪 Labs

Hands-on practice is documented under [`labs/`](labs/).

For each lab, I aim to document:

1. Target / environment
2. Initial reconnaissance
3. Enumeration
4. Attack surface
5. Vulnerability identified
6. Exploitation
7. Privilege escalation
8. Lessons learned
9. Remediation / defensive perspective

> **Important:** All testing documented here is performed against systems I am authorized to assess, such as intentionally vulnerable labs, CTFs, or systems where I have explicit permission.

---

## 📝 Note-Taking Philosophy

I try to write notes using this structure:

### What is it?

A short explanation in my own words.

### Why does it matter?

What security problem does it relate to?

### How does it work?

The underlying technical concept.

### How do I identify it?

What indicators should I look for during an assessment?

### How can it be tested?

Relevant lab methodology and commands.

### What did I learn?

Personal observations and mistakes.

### How can it be mitigated?

The defensive perspective.

---

## 🔍 Quick Reference

Useful entry points:

* [`methodology/`](methodology/) — Assessment methodology
* [`reconnaissance/`](reconnaissance/) — Recon and enumeration
* [`exploitation/`](exploitation/) — Exploitation concepts
* [`privilege-escalation/`](privilege-escalation/) — Privilege escalation
* [`active-directory/`](active-directory/) — Active Directory
* [`web-security/`](web-security/) — Web application security
* [`tools/`](tools/) — Tool notes
* [`labs/`](labs/) — Hands-on practice
* [`references/`](references/) — Books, courses, and documentation

---

## 📈 Progress

I use this repository as a long-term learning record.

Rather than measuring progress by the number of notes or tools I know, I want to measure it by my ability to:

* Understand the underlying technology
* Identify attack surfaces
* Form reasonable hypotheses
* Enumerate systematically
* Explain vulnerabilities clearly
* Reproduce findings in authorized environments
* Build or adapt tools when necessary
* Communicate findings professionally

---

## ⚠️ Ethics & Authorization

This repository is intended for **education, authorized security testing, labs, and research**.

Techniques and tools documented here should only be used against systems where I have explicit permission to test.

The information is provided for educational purposes and does not constitute authorization to access or test any system.

---

## 🚀 Long-Term Goal

Build a practical, searchable OffSec knowledge base that documents not only **what to do**

---

**Learn → Practice → Document → Review → Repeat.**
