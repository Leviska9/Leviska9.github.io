# Technical projects and security activities

The following projects reflect my hands-on experience in authorized academic, lab, and competition environments. I focus on understanding technical behavior, validating findings, and connecting them to defensive security practices.

## Web Application Security Lab

**OWASP Juice Shop / Docker**

**Objective:** Investigate common web application weaknesses in an isolated, repeatable lab environment.

**Approach:** Deployed OWASP Juice Shop in Docker and examined user inputs, authentication flows, and application request behavior. Tested SQL injection, cross-site scripting (XSS), and authentication-bypass weaknesses in the lab.

**Outcome:** Documented technical impact, severity, reproduction conditions, and remediation guidance. The exercise reinforced secure input handling, access-control validation, and the value of communicating findings to developers.

**Tools:** Docker, OWASP Juice Shop, browser developer tools.

## Network Traffic Analysis & Intrusion Detection

**Academic project**

**Objective:** Analyze network traffic and identify security-relevant activity using packet-level evidence.

**Approach:** Examined TCP/IP conversations and protocol behavior in Wireshark, applying display filters to narrow large captures. Traced suspicious connections across hosts and sessions and compared expected behavior with anomalous activity.

**Outcome:** Documented packet-level evidence supporting findings for threat detection and SOC triage. This project strengthened my understanding of evidence-based network investigations.

**Tools:** Wireshark, TCP/IP and protocol analysis.

## SEC504 / GCIH Capture-the-Flag

**Hacker Tools, Techniques & Incident Handling — authorized cyber range**

**Objective:** Apply security assessment techniques and connect offensive findings to incident handling.

**Approach:** Investigated Windows/SMB targets with smbclient, navigated remote directories, and recovered challenge-relevant evidence while troubleshooting connectivity and protocol behavior. Tested web application behavior using SQLmap and browser developer tools, including form and database enumeration, hidden-content discovery, and stored XSS behavior.

**Outcome:** Practiced validating findings through observed behavior and considering what evidence defenders could investigate, how an incident could be scoped, and how findings should be documented.

**Tools:** smbclient, SQLmap, browser developer tools, Linux.

**Related training case study:** [Network Pivoting, TCP Relays & Firewall Security](writeups/netcat-relays.md) — an overview of Netcat, named pipes, asymmetric connectivity, and defensive implications.

## National Cyber League — Fall 2026

**Individual competitor and team captain**

Participated in timed CTF challenges across network traffic analysis, digital forensics, cryptography, and web exploitation. Used a repeatable process: triage the artifact or target, identify evidence sources, select an appropriate tool, and verify the result under time constraints.

**Tools:** Linux command line, Wireshark, Nmap, Autopsy, YARA.

- Individual: 87th percentile overall; 57th of 5,961 in Scanning & Reconnaissance.
- Team: 94th percentile overall; 2,530 / 3,000 points.

[Individual report](https://cyberskyline.com/report/8DV9UC9JFNNL) · [Team report](https://cyberskyline.com/report/WCR49FJ33X7A) · [Competition achievements](awards.md#national-cyber-league-fall-2026)

NCL challenge solutions, flags, and walkthroughs are not published in this portfolio.
