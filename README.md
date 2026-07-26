# Cybersecurity_notes
Web Vulnerability Scanner
[README.md](https://github.com/user-attachments/files/30391230/README.md)
# Mini Web Vulnerability Scanner

A small Python CLI tool that checks a web application for common,
well-known misconfigurations and vulnerability *indicators*. Built as a
learning / portfolio project — not a replacement for tools like Burp
Suite, OWASP ZAP, or Nikto.

## ⚠️ Legal / Ethical Use

Only scan:
- Sites you own, **or**
- Sites you have explicit written permission to test, **or**
- Intentionally vulnerable practice apps: [OWASP Juice Shop](https://owasp.org/www-project-juice-shop/),
  [DVWA](https://github.com/digininja/DVWA), [bWAPP](http://www.itsecgames.com/), or labs on
  TryHackMe / HackTheBox.

Unauthorized scanning of systems is illegal in most countries. The tool
requires explicit confirmation before running against any target.

## What it checks

| Check | What it looks for |
|---|---|
| Security headers | Missing CSP, HSTS, X-Frame-Options, X-Content-Type-Options, Referrer-Policy, Permissions-Policy |
| Cookie flags | Cookies missing `Secure`, `HttpOnly`, or `SameSite` |
| Reflected XSS (indicator) | A harmless marker payload reflected unescaped in the response |
| SQL injection (indicator) | A single-quote probe that triggers a DB error message |
| Open redirect (indicator) | Common redirect params (`redirect`, `url`, `next`...) that send you to an external URL |
| Sensitive file exposure | `.git/config`, `.env`, backup files, etc. reachable at the web root |
| Directory listing | `Index of /` pages on common folders |
| Info disclosure | `Server` / `X-Powered-By` headers revealing software versions |

Every finding is a **signal to investigate manually**, not proof of an
exploitable bug. Real pentesting requires manual verification.

## Setup

```bash
pip install -r requirements.txt
```

## Usage

```bash
python webvuln_scanner.py https://your-test-target.com
```

Save a JSON report too:

```bash
python webvuln_scanner.py https://your-test-target.com --json report.json
```

Skip the interactive confirmation (e.g. in a CI pipeline you control):

```bash
python webvuln_scanner.py https://your-test-target.com --yes-i-have-permission
```

## Example: testing against a safe local target

Spin up OWASP Juice Shop locally with Docker:

```bash
docker run -d -p 3000:3000 bkimminich/juice-shop
python webvuln_scanner.py http://localhost:3000
```

## How to extend this for a stronger portfolio project

- Add authenticated scanning (pass session cookies/headers).
- Add a crawler to discover more URLs/parameters instead of hardcoded ones.
- Add rate limiting / concurrency controls for larger sites.
- Add a simple HTML report generator (Jinja2) instead of just console/JSON.
- Add CVE lookup for detected software versions (e.g. via the NVD API).
- Write unit tests against a mocked HTTP server (`responses` library) for each check.

## Disclaimer

This project is for education and authorized security testing only. The
author/user is responsible for ensuring all scans are legal and authorized.
