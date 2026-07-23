# Phishing Email & URL Investigation — IONOS Webmail Impersonation

## Overview
A SOC-analyst-style investigation of a phishing URL impersonating the IONOS webmail login portal, hosted on a compromised legitimate business domain. This project demonstrates the end-to-end triage workflow used to analyze, validate, and respond to a phishing threat — from indicator collection through to detection engineering.

## Objective
Investigate a suspicious URL end-to-end: validate maliciousness across multiple threat intel sources, analyze the underlying infrastructure, extract IOCs, map findings to MITRE ATT&CK, and produce a detection rule and full incident report.

## Tools Used
- **VirusTotal** — multi-vendor URL reputation scanning
- **urlscan.io** — live scan, DNS/TLS metadata, Google Safe Browsing verdict
- **DomainTools WHOIS** — domain registration and infrastructure history
- **MITRE ATT&CK Navigator** — technique mapping
- **Splunk SPL** — sample detection rule

## Key Findings
- URL flagged malicious by VirusTotal (Emsisoft: Phishing, Netcraft: Malicious) and Google Safe Browsing
- Hosted on `mengotti-couture.com` — a **626-day-old legitimate domain that was compromised**, not attacker-registered
- Domain status: "Registered And No Website," shared hosting IP with 16 other sites (InMotion Hosting)
- TLS certificate freshly issued (3-month validity) — consistent with short-lived phishing infrastructure
- Two-stage credential-harvesting kit path (`IONOS_webmail_2_stage`) targeting webmail credentials

## Methodology
1. URL reputation check via VirusTotal
2. Live infrastructure scan via urlscan.io (DNS, TLS, Safe Browsing)
3. WHOIS/domain history analysis via DomainTools
4. Email header analysis methodology (SPF/DKIM/DMARC validation) — demonstrated on a representative sample
5. IOC extraction and MITRE ATT&CK mapping
6. Detection rule authored in Splunk SPL

## MITRE ATT&CK Mapping
| Tactic | Technique | ID |
|---|---|---|
| Initial Access | Phishing: Spearphishing Link | T1566.002 |
| Credential Access | Input Capture: Web Portal Capture | T1056.003 |
| Resource Development | Compromise Infrastructure: Domains | T1584.001 |

## IOCs
| Type | Value |
|---|---|
| Malicious URL | `https://mengotti-couture.com/IONOS_webmail_2_stage/0/IONOS_webmail/ind...` |
| Domain | `mengotti-couture.com` |
| IP | `144.208.75.100` |
| Registrar | GoDaddy.com, LLC |

## Full Report
📄 [Phishing_Investigation_Report.pdf](./report/Phishing_Investigation_Report.pdf) — full write-up with screenshots, IOC table, impact assessment, and detection rule.

## Author
**Mohammed Shakir** — Aspiring SOC Analyst L1
[LinkedIn](https://linkedin.com/in/mohammed-shakir-cyber) | [GitHub](https://github.com/MDSHAKIR02)
