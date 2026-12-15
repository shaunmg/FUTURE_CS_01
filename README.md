# FUTURE_CS_01 – Website Vulnerability Assessment

A cybersecurity internship project completed as part of the **Future Interns Cyber Security Internship Program (2026)**.

## Project Overview
The objective of this assessment is to evaluate a live, publicly accessible web application for common security misconfigurations, exposed services, and client-side weaknesses from an ethical security auditor's perspective—translating technical findings into clear, actionable business remediation.

## Target & Scope
* **Website Tested:** `https://juice-shop.herokuapp.com` (OWASP Juice Shop – Official Public Demo Environment)
* **Assessment Date:** December 15, 2026
* **Scope Classification:** **Read-Only / Passive Scope**
  * **Allowed:** Public-facing pages, passive traffic inspection, HTTP security header checks, cookie attribute analysis, and non-intrusive top-port service discovery.
  * **Strictly Excluded:** Active exploitation, SQL injection, XSS payload injection, brute-force attacks, login bypasses, and Denial-of-Service (DoS) testing.

## Tools Used
* **Browser Developer Tools (Chrome DevTools):** Inspected live HTTP response headers, CORS policies, caching directives, and cookie security attributes (`Secure`, `HttpOnly`, `SameSite`).
* **Nmap (`v7.993`):** Performed non-intrusive service and port discovery (`nmap -sV --top-ports 100`) to verify exposed ports and infrastructure banners.
* **OWASP ZAP (`v2.17.1` – Safe Mode):** Conducted passive proxy inspection across public pages to identify missing security headers, storage leaks, and information disclosures without sending active attack payloads.
* **Canva:** Designed the client-ready Vulnerability Assessment Report PDF.

## Summary of Key Findings
| # | Finding | Severity | Tool(s) | Recommended Fix |
| :--- | :--- | :--- | :--- | :--- |
| 1 | **Content Security Policy (CSP) Header Not Set** | **Medium** | DevTools, OWASP ZAP | Enforce a strict `Content-Security-Policy` header restricting trusted script and asset sources. |
| 2 | **Overly Permissive CORS Policy (`Access-Control-Allow-Origin: *`)** | **Medium** | DevTools, OWASP ZAP | Replace the wildcard `*` with an explicit allowlist of trusted origins. |
| 3 | **Missing Anti-Clickjacking Header on Sub-Resources** | **Medium** | OWASP ZAP | Apply `X-Frame-Options: SAMEORIGIN` (or `DENY`) and CSP `frame-ancestors 'self'` globally across all routes. |
| 4 | **Session / Tracking Identifiers in URL or Browser Storage** | **Medium** | OWASP ZAP | Transmit session identifiers exclusively via `HttpOnly`, `Secure` cookies rather than URLs or `sessionStorage`. |
| 5 | **Missing HTTP Strict Transport Security (HSTS) Header** | **Low** | DevTools, OWASP ZAP | Add `Strict-Transport-Security: max-age=31536000; includeSubDomains; preload`. |
| 6 | **Cookies Missing Security Attributes (`Secure`, `HttpOnly`, `SameSite`)** | **Low** | DevTools | Set `Secure`, `HttpOnly`, and `SameSite=Lax` flags across all application cookies. |
| 7 | **Private IP Disclosure & Missing `X-Content-Type-Options` on Secondary Assets** | **Low** | OWASP ZAP | Strip internal IP headers at the proxy layer and enforce `X-Content-Type-Options: nosniff` globally. |
| 8 | **Server & Cloud Stack Disclosure (`Heroku`, `X-Recruiting`)** | **Informational** | Nmap, DevTools, ZAP | Minimize verbose server banners and remove non-essential custom headers in production. |

## Repository Structure
```text
FUTURE_CS_01/
├── reconnaissance/     # Target DNS, port summary, and passive recon notes
├── report/             # Final Canva Vulnerability Assessment Report (PDF)
├── scan-results/       # Raw Nmap terminal output and OWASP ZAP HTML passive scan report
├── screenshots/        # Supporting evidence (DevTools headers/cookies, Nmap, OWASP ZAP alerts)
└── README.md           # Project scope, methodology, and findings summary
