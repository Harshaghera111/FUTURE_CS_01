# Assessment Scope – Vulnerability Assessment Task 1

**Program:** Future Interns – Cyber Security Internship
**Task:** Task 1 – Passive Vulnerability Assessment
**Prepared By:** Harsh Aghera
**Date:** July 2026

---

## 1. Target Application

| Field | Details |
|---|---|
| **Application Name** | OWASP Juice Shop |
| **Application Type** | Intentionally Vulnerable Web Application (Training) |
| **Version** | v17.x |
| **URL** | `http://localhost:3000` |
| **Hosting Environment** | Local machine – Windows 10/11 |
| **Maintained By** | Open Worldwide Application Security Project (OWASP) |

**About OWASP Juice Shop:**
OWASP Juice Shop is an open-source, intentionally insecure web application built for security training, education, and awareness. It is designed to contain real-world vulnerabilities spanning the OWASP Top 10 and beyond, making it a safe and legal environment for practising penetration testing and vulnerability assessment techniques. It is **not a production system** and contains deliberate weaknesses by design.

---

## 2. Assessment Type

| Attribute | Value |
|---|---|
| **Assessment Category** | Passive Vulnerability Assessment |
| **Testing Approach** | Passive / Read-Only – No exploitation performed |
| **Authorization Status** | Self-authorized – training application running locally |
| **Assessment Standard** | Aligned with OWASP methodology and internship task requirements |

This assessment is classified as **passive** because no active attacks, payloads, injections, brute-force attempts, or vulnerability exploitation were performed at any stage. All tools were used in observation and reconnaissance mode only.

---

## 3. Scope Boundaries

### In Scope

| Item | Description |
|---|---|
| Port scanning | Nmap `sV` service version scan against `localhost` |
| API traffic inspection | Browser Developer Tools – Network panel (Fetch/XHR) |
| HTTP response header review | Analysis of headers returned by the application |
| Proxy traffic observation | OWASP ZAP proxy configured and proxy history reviewed |
| Documentation and reporting | All findings documented in markdown and formal report |

### Out of Scope

| Item | Reason |
|---|---|
| Active exploitation of vulnerabilities | Outside internship task scope; not authorized |
| Authentication bypass or credential attacks | Active attack – not permitted |
| SQL Injection, XSS, or injection testing | Active attack – not permitted |
| Scanning any external or production system | Only localhost was in scope |
| Automated active scanning (ZAP Active Scan) | Not performed; passive observation only |
| Social engineering or phishing | Outside scope |

---

## 4. Rules of Engagement

1. All testing was performed exclusively against the local OWASP Juice Shop instance.
2. No network traffic was sent to any external system as part of the assessment (connectivity check requests from Chrome are browser-generated, not assessor-initiated).
3. No credentials were attempted, bypassed, or stolen.
4. No data was modified, deleted, or exfiltrated.
5. The assessment was conducted in a Windows local environment with no third-party systems impacted.
6. All evidence was captured through screenshots and markdown documentation only.

---

## 5. Tools Authorized

| Tool | Version | Use |
|---|---|---|
| Nmap | 7.99 | Port and service reconnaissance |
| Browser Developer Tools | Chrome DevTools | API and header inspection |
| OWASP ZAP | 2.17.0 | Proxy setup and passive traffic observation |

---

## 6. Limitations

- OWASP ZAP proxy did not capture direct Juice Shop traffic due to local browser proxy configuration constraints. Browser Developer Tools were used as the primary traffic analysis method.
- The Nmap scan was limited to `localhost` (127.0.0.1) and did not target any external hosts.
- This assessment does not constitute a comprehensive penetration test or a complete security audit of OWASP Juice Shop.

---

## 7. Ethical Statement

This assessment was conducted strictly within the boundaries defined above. OWASP Juice Shop is an intentionally vulnerable application created for security training, and all activities performed are within the intended use of the application. No exploitation beyond passive observation was performed, and no real systems or users were affected.
