# Browser Developer Tools – Analysis

**Tool:** Google Chrome Browser Developer Tools (DevTools)
**Panel Used:** Network (Fetch/XHR filter)
**Target:** OWASP Juice Shop (`http://localhost:3000`)
**Screenshot:** `../Screenshots/browser_network_api.png`

---

## Objective

To inspect HTTP API requests made by OWASP Juice Shop during normal page load and user interaction, and to review HTTP response headers for security-relevant configuration.

---

## Observation 1 – API Endpoints Identified

The Network panel (Fetch/XHR filter) captured the following API requests made by the application on initial page load. All requests returned HTTP `200 OK`.

| Endpoint | Method | Status | Type |
|---|---|---|---|
| `/Challenges?name=Score%20...` | GET | 200 | XHR |
| `/languages` | GET | 200 | XHR |
| `/application-version` | GET | 200 | XHR |
| `/application-configuration` | GET | 200 | XHR |
| `/Quantitys/` | GET | 200 | XHR |
| `/search?q=` | GET | 200 | XHR |
| `socket.io?EIO=4&transport=p...` | GET | 200 | XHR |

> **Screenshot Reference:** `../Screenshots/browser_network_api.png`

**Analysis:**

OWASP Juice Shop operates as a single-page application (SPA) built with Angular. On page load, it performs multiple asynchronous REST API calls to fetch configuration, product listings, challenge scores, language settings, and establish a WebSocket connection via Socket.IO.

The exposure of endpoints such as `/application-configuration` and `/application-version` without visible authentication on initial load is consistent with the known intentional design of OWASP Juice Shop for training purposes. In a production application, such endpoints should be protected by access controls.

No vulnerability is concluded from API enumeration alone at this stage; however, the presence of unauthenticated admin configuration endpoints (e.g., `/rest/admin/application-configuration`) warrants further review in a production context.

---

## Observation 2 – HTTP Response Headers

The Headers panel for the `/rest/admin/application-configuration` endpoint revealed the following response headers:

| Header | Value | Security Implication |
|---|---|---|
| `Access-Control-Allow-Origin` | `*` | Overly permissive CORS policy — allows any origin to read responses |
| `Referrer-Policy` | `strict-origin-when-cross-origin` | Appropriate policy; limits referrer information on cross-origin requests |
| `Connection` | `keep-alive` | Standard connection management header |
| `Content-Encoding` | `br` | Brotli compression enabled |

> **Screenshot Reference:** `../Screenshots/response_headers_general.png`

**Analysis of `Access-Control-Allow-Origin: *`:**

A wildcard CORS policy (`*`) on a sensitive endpoint such as `/rest/admin/application-configuration` means that any web origin can make a cross-origin request and read the response. In a production application, this would represent a misconfiguration. For OWASP Juice Shop, this is an intentional design weakness used for training.

**Headers Not Observed on this endpoint (via DevTools):**

The following security headers were noted in the Nmap service fingerprint response data but were not directly visible in the DevTools Headers panel for this specific endpoint:

- `X-Content-Type-Options: nosniff`
- `X-Frame-Options: SAMEORIGIN`

These headers may be present on other endpoints or the main HTML document. Their presence or absence should be verified individually per endpoint in a complete assessment.

---

## Conclusion

Browser Developer Tools provided visibility into the application's API surface and HTTP response headers without any active probing or exploitation. The wildcard CORS policy on the admin configuration endpoint is the most noteworthy observation from this phase of the assessment and is consistent with OWASP Juice Shop's documented intentional vulnerabilities.

No injection, manipulation, or active attack was performed during this phase.
