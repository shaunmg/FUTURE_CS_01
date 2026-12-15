# Screenshots & Evidence

This directory contains visual evidence collected during the read-only passive vulnerability assessment of `https://juice-shop.herokuapp.com` on December 15, 2026.

## Evidence Index
* **`01_devtools_response_headers.png`** — Chrome DevTools Network tab showing HTTP response headers, missing `Content-Security-Policy` and `Strict-Transport-Security` headers, and wildcard CORS (`Access-Control-Allow-Origin: *`).
* **`02_devtools_cookies.png`** — Chrome DevTools Application tab showing cookies (`language`, `welcomebanner_status`) lacking `Secure`, `HttpOnly`, and `SameSite` flags.
* **`03_nmap_scan.png`** — Terminal output from non-intrusive service discovery (`nmap -sV --top-ports 100 juice-shop.herokuapp.com`) confirming only ports `80/tcp` and `443/tcp` are open.
* **`04_zap_alerts.png`** — OWASP ZAP (`v2.17.1`, Safe Mode) passive inspection results listing 11 alerts across Medium, Low, and Informational severity levels.

## Privacy & Scope Note
All screenshots were captured during passive, read-only inspection of public endpoints and cropped to exclude local browser bars and personal session data.

**Status:** Completed
