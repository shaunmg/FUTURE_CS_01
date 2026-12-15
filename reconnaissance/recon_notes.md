# Passive Reconnaissance Notes

## Target Details
* **Target URL:** `https://juice-shop.herokuapp.com`
* **Primary Domain:** `juice-shop.herokuapp.com`
* **Assessment Date:** December 15, 2026
* **Scope:** Strict Read-Only / Passive Analysis (Public-Facing Assets Only)

## DNS & Infrastructure Resolution
* **Resolved IPv4 Addresses:** `75.2.17.243` (scanned), `166.117.220.134`, `166.117.223.131`, `166.117.24.213`
* **Reverse DNS (rDNS):** `ac6596540076cca96.awsglobalaccelerator.com`
* **Hosting / Routing Stack:** AWS Global Accelerator & Heroku Router (`Server: Heroku`, `Via: 2.0 heroku-router`)

## Open Ports & Exposed Services (Top 100 TCP Ports)
| Port | State | Service | Observed Banner / Version |
| :--- | :--- | :--- | :--- |
| `80/tcp` | Open | `http` | `heroku-router` |
| `443/tcp` | Open | `ssl/http` | `Golang net/http server` / `Heroku` |
| *Other 98 ports* | Filtered | — | No response (non-web ports properly restricted) |

## HTTP Response Header Observations
* **Present Security Controls:**
  * `X-Frame-Options: SAMEORIGIN` (on root document)
  * `X-Content-Type-Options: nosniff` (on root document)
  * `Referrer-Policy: strict-origin-when-cross-origin`
  * `Permissions-Policy: payment=(self)`
* **Missing or Misconfigured Headers:**
  * `Content-Security-Policy` (CSP): Missing
  * `Strict-Transport-Security` (HSTS): Missing
  * `Access-Control-Allow-Origin`: Set to wildcard `*`
  * `X-Recruiting`: Custom header disclosing internal route (`/#/jobs`)

## Cookie & Client Storage Observations
* **Cookies Observed:** `language` (`en`) and `welcomebanner_status` (`dismiss`)
* **Cookie Security Flags:** Missing `Secure`, `HttpOnly`, and `SameSite` attributes
* **Browser Storage:** Tracking/session identifiers observed in `sessionStorage` during passive inspection

## Passive Commands Executed
```bash
# 1. DNS Lookup
nslookup juice-shop.herokuapp.com

# 2. Non-Intrusive Top-100 Port & Service Banner Scan
nmap -sV --top-ports 100 juice-shop.herokuapp.com
