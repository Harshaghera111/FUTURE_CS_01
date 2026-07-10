# Nmap – Port Scan Analysis

**Tool:** Nmap 7.99
**Target:** `localhost` (127.0.0.1)
**Command:** `nmap -sV localhost`
**Screenshot:** `../Screenshots/nmap_scan.png`
**Scan Duration:** 125.62 seconds
**Date:** 2026-07-10

---

## Objective

To identify open TCP ports and running services on the local machine hosting OWASP Juice Shop, establishing the network-level reconnaissance baseline for the assessment.

---

## Scan Results

```
Starting Nmap 7.99 ( https://nmap.org ) at 2026-07-10 10:43 +0530
Nmap scan report for localhost (127.0.0.1)
Host is up (0.00011s latency).
Not shown: 996 closed tcp ports (reset)

PORT     STATE  SERVICE        VERSION
135/tcp  open   msrpc          Microsoft Windows RPC
445/tcp  open   microsoft-ds?
3000/tcp open   ppp?
9080/tcp open   glrpc?

Service Info: OS: Windows; CPE: cpe:/o:microsoft:windows

Nmap done: 1 IP address (1 host up) scanned in 125.62 seconds
```

> **Screenshot Reference:** `../Screenshots/nmap_scan.png`

---

## Port-by-Port Analysis

### Port 135 – Microsoft Windows RPC (`msrpc`)

| Field | Detail |
|---|---|
| **Port** | 135/tcp |
| **State** | Open |
| **Service** | Microsoft Windows RPC (Remote Procedure Call) |
| **Classification** | Windows Host Service |

**Observation:** Port 135 is a standard Windows operating system service used for Remote Procedure Call (DCOM). Its presence is expected on any Windows host and is unrelated to OWASP Juice Shop. This port is not exposed beyond the local loopback interface in this assessment context.

---

### Port 445 – SMB (`microsoft-ds`)

| Field | Detail |
|---|---|
| **Port** | 445/tcp |
| **State** | Open |
| **Service** | Microsoft Directory Services / SMB |
| **Classification** | Windows Host Service |

**Observation:** Port 445 is used by the Windows Server Message Block (SMB) protocol. Its presence is expected on a Windows system. Like port 135, this is a host-level service and is not associated with OWASP Juice Shop. In a production environment, SMB ports should not be exposed externally; within a local loopback context, this is a standard finding.

---

### Port 3000 – OWASP Juice Shop (HTTP)

| Field | Detail |
|---|---|
| **Port** | 3000/tcp |
| **State** | Open |
| **Service** | HTTP (Node.js / OWASP Juice Shop) |
| **Classification** | Target Application |

**Observation:** Port 3000 is the primary listening port for the OWASP Juice Shop application. Nmap reported the service as `ppp?` because the service fingerprint did not match a known Nmap service signature. The Nmap service probe response, however, contained clear Juice Shop indicators in the HTTP response body, including references to `OWASP Juice Shop`, `SPDX-License-Identifier: MIT`, and standard Angular SPA HTML structure.

Key security headers observed in the Nmap service fingerprint response data:

| Header | Value |
|---|---|
| `X-Content-Type-Options` | `nosniff` |
| `X-Frame-Options` | `SAMEORIGIN` |
| `Feature-Policy` | `payment 'self'` |
| `Access-Control-Allow-Origin` | `*` |
| `Access-Control-Allow-Methods` | `GET, HEAD, PUT, PATCH, POST, DELETE` |

The presence of `X-Content-Type-Options: nosniff` and `X-Frame-Options: SAMEORIGIN` are positive security controls. However, the `Access-Control-Allow-Origin: *` wildcard CORS policy is an intentional weakness in Juice Shop, allowing cross-origin access from any domain.

---

### Port 9080 – Additional HTTP Service

| Field | Detail |
|---|---|
| **Port** | 9080/tcp |
| **State** | Open |
| **Service** | HTTP (unidentified — `glrpc?`) |
| **Classification** | Secondary local service |

**Observation:** Port 9080 was found open and responding to HTTP requests. Nmap could not definitively identify the service (`glrpc?`). The service probe responses indicate HTTP redirect behaviour (`301 Moved Permanently` to `about:blank`). This port does not appear to serve OWASP Juice Shop content and may be associated with another local application or development tool running on the machine.

> **Note:** OWASP ZAP was configured to listen on port **8080**, not 9080. Port 8080 does not appear in this scan output, indicating it was not detected as open at the time the scan was performed, or it was filtered. This does not affect the assessment, as ZAP's proxy configuration was confirmed separately through the ZAP application interface.

---

## Summary Table

| Port | State | Service | Source |
|---|---|---|---|
| 135 | Open | Microsoft Windows RPC | Windows OS |
| 445 | Open | SMB / Microsoft-DS | Windows OS |
| 3000 | Open | OWASP Juice Shop (HTTP) | Target Application |
| 9080 | Open | Unknown HTTP service | Local environment |

---

## Conclusion

The Nmap service scan successfully identified the target application (OWASP Juice Shop) running on port 3000 and confirmed that the host is accessible on the local loopback interface. Windows system services on ports 135 and 445 are expected findings on a Windows host and are not related to the Juice Shop application. The scan established the network-level baseline for this passive assessment. No vulnerabilities are concluded from this reconnaissance scan alone.