# Scan Results

This directory contains the raw scan outputs and passive security assessment logs generated during the read-only assessment of `https://juice-shop.herokuapp.com` on December 15, 2026.

## Contents
* **`nmap_scan.txt`** — Non-intrusive service and top-100 TCP port discovery output (`nmap -sV --top-ports 100 juice-shop.herokuapp.com`), confirming only standard web ports (`80/tcp` and `443/tcp`) are open and all other 98 scanned ports are filtered.
* **`zap_passive_scan_report.html`** — Exported OWASP ZAP (`v2.17.1`, Safe Mode) passive inspection report detailing 11 passive alerts (4 Medium, 4 Low, 3 Informational) across public pages.

## Tools & Execution Scope
* **Nmap (`v7.993`):** Non-intrusive service version detection (`-sV --top-ports 100`).
* **OWASP ZAP (`v2.17.1`):** Read-only passive proxy inspection in **Safe Mode** (zero active attack payloads).

**Status:** Completed
