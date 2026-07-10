<<<<<<< HEAD
# Future Interns – Cyber Security Internship | Task 1

## Vulnerability Assessment of OWASP Juice Shop

**Intern:** Harsh Aghera
**Program:** Future Interns – Cyber Security Track
**Task:** Task 1 – Vulnerability Assessment
**Date:** July 2026

---

## Project Overview

This repository documents a structured passive vulnerability assessment conducted against **OWASP Juice Shop** — an intentionally vulnerable web application designed for security training and education. The assessment was performed in a controlled, local environment as part of the Future Interns Cyber Security internship program.

OWASP Juice Shop is maintained by the Open Worldwide Application Security Project (OWASP) and is widely used for practising web application security testing techniques in a safe, authorized environment.

---

## Objective

The primary objective of this assessment was to:

- Identify exposed services and open ports on the locally hosted application.
- Inspect HTTP API traffic and application behaviour using Browser Developer Tools.
- Analyse HTTP security response headers for misconfiguration or absence.
- Configure OWASP ZAP and observe proxy-level traffic during a passive analysis phase.
- Document all findings accurately without performing any exploitation or active attacks.

---

## Scope

| Item | Details |
|---|---|
| **Target Application** | OWASP Juice Shop v17.x |
| **Target URL** | `http://localhost:3000` |
| **Assessment Type** | Passive – No exploitation performed |
| **Environment** | Local machine (Windows 10/11) |
| **Authorization** | Self-authorized training environment |
| **Out of Scope** | Any live/production system; active exploitation; brute-force attacks |

---

## Tools Used

| Tool | Version | Purpose |
|---|---|---|
| **Nmap** | 7.99 | Port scanning and service version detection |
| **Browser Developer Tools** | Chrome DevTools | API traffic inspection and HTTP header analysis |
| **OWASP ZAP** | 2.17.0 | Proxy setup and passive traffic observation |

---

## Methodology

This assessment followed a **passive security testing** approach aligned with standard reconnaissance and analysis practices.

**Phases:**

1. **Reconnaissance** — Nmap service scan (`nmap -sV localhost`) to identify open ports and running services.
2. **API Traffic Analysis** — Browser Developer Tools (Network panel) used to intercept and review HTTP API requests and response headers.
3. **Proxy Observation** — OWASP ZAP configured as a local proxy (localhost:8080) in Standard Mode; proxy history reviewed.
4. **Documentation** — All findings recorded with supporting screenshots and markdown evidence files.

> No exploitation, active scanning, brute-force, or injection attacks were performed at any stage of this assessment.

---

## Repository Structure

```
FUTURE_CS_01/
├── README.md                          # Project overview and summary
├── Evidence/
│   ├── browser_analysis.md            # Browser Developer Tools findings
│   ├── nmap_analysis.md               # Nmap scan results and analysis
│   └── zap_analysis.md                # OWASP ZAP proxy setup and observations
├── Resources/
│   └── assessment_scope.md            # Scope definition and assessment boundaries
├── Report/
│   └── Vulnerability_Assessment_Report.md   # Full formal vulnerability assessment report
└── Screenshots/
    ├── juice_shop_homepage.png         # OWASP Juice Shop running at localhost:3000
    ├── browser_network_api.png         # Browser DevTools – Network panel (API requests)
    ├── response_headers_general.png    # HTTP response headers (application-configuration endpoint)
    ├── nmap_scan.png                   # Nmap -sV scan output
    ├── zap_home.png                    # OWASP ZAP 2.17.0 – Welcome screen and proxy config
    └── zap_history.png                 # OWASP ZAP – Proxy History panel
```

---

## Key Findings

| # | Finding | Severity | Evidence |
|---|---|---|---|
| 1 | Port 3000 open – OWASP Juice Shop HTTP service | Informational | `nmap_scan.png` |
| 2 | Windows system ports 135 (RPC) and 445 (SMB) open on localhost | Informational | `nmap_scan.png` |
| 3 | `Access-Control-Allow-Origin: *` observed on admin API endpoint | Low | `response_headers_general.png` |
| 4 | Multiple internal REST API endpoints exposed without authentication indicators | Informational | `browser_network_api.png` |
| 5 | OWASP ZAP proxy configured; no direct Juice Shop traffic captured in proxy history | Informational | `zap_history.png` |

> **Note:** All findings are based on observed evidence. OWASP Juice Shop is intentionally designed with security weaknesses for educational purposes. Findings are documented as observations, not production vulnerabilities.

---

## Screenshots

### OWASP Juice Shop – Homepage
![OWASP Juice Shop Homepage](Screenshots/juice_shop_homepage.png)

### Browser Developer Tools – Network Panel (API Traffic)
![Browser Network API](Screenshots/browser_network_api.png)

### HTTP Response Headers – application-configuration Endpoint
![Response Headers](Screenshots/response_headers_general.png)

### Nmap Service Scan Output
![Nmap Scan](Screenshots/nmap_scan.png)

### OWASP ZAP – Welcome Screen and Proxy Configuration
![ZAP Home](Screenshots/zap_home.png)

### OWASP ZAP – Proxy History Panel
![ZAP History](Screenshots/zap_history.png)

---

## Conclusion

This assessment successfully demonstrated core passive vulnerability assessment techniques against OWASP Juice Shop. Open ports were enumerated, API traffic was analysed, HTTP security headers were reviewed, and OWASP ZAP was configured for proxy-based observation. All activities remained within the authorized, read-only scope. No systems were harmed and no exploitation was attempted.

The findings provide a foundation for understanding how web application reconnaissance and passive analysis are conducted in professional security engagements.

---

*Submitted as part of the Future Interns Cyber Security Internship Program – Task 1.*
=======
# FUTURE_CS_01
Cyber Security Internship – Task 1: Vulnerability Assessment Report for a Live Website
>>>>>>> 876d9506d3440d0107e8ca66e53de8393baa78df
