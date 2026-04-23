# 🔍 SOC Investigation Reports

> Real-world security incident investigation reports
> conducted using Microsoft Sentinel and Splunk ES.
> Author: Thumma Lakshmikanth Gari Dinesh
> Role: Junior SOC Analyst

---

## 📋 Report Index

| # | Report | Severity | Tool |
|---|--------|----------|------|
| 1 | Coordinated Brute Force + DDoS Attack | 🔴 Critical | Sentinel + Splunk |

---

# 📄 Report 1 — Coordinated Brute Force + DDoS Attack Campaign

## 1. Incident Overview

| Field | Details |
|-------|---------|
| **Report Date** | 22-23 April 2026 |
| **Analyst** | Thumma Lakshmikanth Gari Dinesh |
| **Severity** | 🔴 Critical |
| **Status** | Investigated |
| **Tools Used** | Microsoft Sentinel + Splunk Enterprise Security |
| **Classification** | True Positive |

---

## 2. Executive Summary

A coordinated cyber attack campaign was detected
across both Microsoft Sentinel and Splunk Enterprise
Security environments. The attack involved multiple
phases including reconnaissance through port scanning,
DDoS attempts via excessive firewall denials, credential
stuffing targeting admin accounts, and suspicious
internal machine activity indicating possible compromise.
The persistent threat actor IP 79.124.62.122 was
identified across multiple attack vectors.

---

## 3. Attack Timeline

| Time | Activity | Tool | Severity |
|------|----------|------|----------|
| Phase 1 | Port Scanning — 1137 ports scanned | Splunk | 🔴 Critical |
| Phase 2 | DDoS — 4,426 firewall denials | Splunk | 🔴 Critical |
| Phase 3 | Brute Force — 12,624 failed logins | Sentinel | 🔴 Critical |
| Phase 4 | Botnet Attack — 85.11.187.x subnet | Splunk | 🔴 Critical |
| Phase 5 | Internal Compromise — 192.168.0.24 | Splunk | 🔴 Critical |
| Phase 6 | Sentinel AUTO-detected — 7 HIGH alerts | Sentinel | 🔴 Critical |

---

## 4. Findings — Microsoft Sentinel

### 4.1 Failed Login Detection
- **EventID:** 4625
- **Top Account:** ADMINISTRATOR — 12,624 failures
- **Machine:** WindowsVM
- **Verdict:** 🔴 True Positive — Brute Force Attack

### 4.2 Brute Force Detection
- **Attacking IP:** 154.210.208.228
- **Rate:** 299 attempts per hour
- **Duration:** 8+ hours continuously
- **Verdict:** 🔴 True Positive — Automated Attack Tool

### 4.3 Security Alerts
- **Total HIGH Alerts:** 7
- **Alert Name:** Malicious Login Detected
- **Provider:** ASI NRT Alerts (Microsoft)
- **Verdict:** 🔴 True Positive — Auto-confirmed by Sentinel

### 4.4 Incidents by Severity
- **Total Incidents:** 9
- **High Severity:** 9 (100%)
- **Verdict:** 🔴 All incidents critical priority

---

## 5. Findings — Splunk Enterprise Security

### 5.1 Port Scanning
- **Attacking IP:** 79.124.62.122
- **Unique Ports Scanned:** 1,137
- **Total Events:** 692,068
- **Verdict:** 🔴 True Positive — Automated Scanner

### 5.2 DDoS — Firewall Deny
- **Top Attacker:** 79.124.62.122 — 4,426 denials
- **Internal Suspicious:** 192.168.0.125 — 2,825 denials
- **Total Events:** 33,396
- **Verdict:** 🔴 True Positive — Active DDoS

### 5.3 Botnet Attack
- **Attacking Subnet:** 85.11.187.0/24
- **Target:** admin account
- **Attempts per IP:** ~990 each
- **Total Events:** 98,538
- **Verdict:** 🔴 True Positive — Botnet Confirmed

### 5.4 Internal Compromise
- **Most Suspicious:** 192.168.0.24 — 101,431 attempts
- **Second:** 192.168.0.3 — 28,752 attempts
- **Verdict:** 🔴 True Positive — Internal machines compromised

### 5.5 Network Traffic Analysis
- **Total Traffic:** 2,390,839 events
- **Blocked Rate:** ~1,900 per hour consistently
- **Peak Attack:** 16:00-17:00 hours
- **Verdict:** Network under continuous attack

---

## 6. Threat Actor Profile

| Attribute | Details |
|-----------|---------|
| **Primary IP** | 79.124.62.122 |
| **Secondary IP** | 154.210.208.228 |
| **Botnet Subnet** | 85.11.187.0/24 |
| **Attack Type** | Coordinated — Recon + DDoS + Credential Stuffing |
| **Tools Used** | Automated port scanner + Botnet |
| **Target** | Admin accounts + Web services |
| **Persistence** | IP appeared in 4+ separate queries |

---

## 7. MITRE ATT&CK Mapping

| Tactic | Technique | Evidence |
|--------|-----------|---------|
| **Reconnaissance** | T1046 — Network Scanning | Port scanning 1137 ports |
| **Initial Access** | T1110 — Brute Force | 12,624 failed logins |
| **Impact** | T1498 — DDoS | 4,426 firewall denials |
| **Credential Access** | T1078 — Valid Accounts | Admin account targeted |
| **Lateral Movement** | T1021 — Remote Services | Internal IP 192.168.0.24 |

---

## 8. Recommended Actions

### Immediate Actions 🔴
- Block IP **79.124.62.122** on all firewalls
- Block IP **154.210.208.228** immediately
- Block entire subnet **85.11.187.0/24**
- Lock **ADMINISTRATOR** account
- Isolate machine **192.168.0.24** from network

### Short Term Actions 🟡
- Enable account lockout policy
- Implement MFA for all admin accounts
- Review and update firewall rules
- Conduct forensic analysis on 192.168.0.24

### Long Term Actions 🟢
- Implement geo-blocking for suspicious regions
- Deploy honeypot to detect future reconnaissance
- Regular vulnerability assessments
- Security awareness training

---

## 9. Conclusion

A sophisticated coordinated attack campaign was
successfully detected and documented using Microsoft
Sentinel and Splunk Enterprise Security. The attack
followed a classic kill chain pattern — from
reconnaissance to credential attacks to potential
internal compromise. All findings were classified
as True Positives with critical severity requiring
immediate escalation and remediation.

---

## 📸 Evidence Screenshots

### Microsoft Sentinel Evidence:
- Failed Login Detection Results
- Brute Force IP Detection
- Security Alerts Dashboard
- Incidents by Severity

### Splunk Evidence:
- Incident Review Dashboard (3191 Notables)
- Port Scanning Results
- Firewall Deny DDoS Results
- Botnet Attack Evidence
- Network Traffic Timechart

---

## 🛠️ Tools Used
- Microsoft Sentinel (KQL)
- Splunk Enterprise Security (SPL)
- Fortigate Firewall Logs
- ASI NRT Alert Rules

## 📫 Connect With Me
- LinkedIn: linkedin.com/in/dineshtl
- GitHub: github.com/Dineshtl
- Email: dineshtl821@gmail.com# SOC-Investigation-Reports
Incident investigation reports
