# SecureShop

<div align="center">

![Python](https://img.shields.io/badge/Python-3.10%2B-blue?logo=python&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-3.0.3-black?logo=flask&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-3-blue?logo=sqlite&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green)
![Security](https://img.shields.io/badge/Security-Hardened-red?logo=shield)

**A deliberately built-and-hardened e-commerce web application for the CET431 Software Security course.**  
Phase 1 introduced the attack surface. Phase 2 closed it — 21 findings fixed, 20 automated attack scripts, all BLOCKED.

</div>

---

## Table of Contents

- [Overview](#overview)
- [Architecture](#architecture)
- [Features](#features)
- [Security Hardening](#security-hardening)
- [Getting Started](#getting-started)
- [Demo Credentials](#demo-credentials)
- [Running the Attack Suite](#running-the-attack-suite)
- [Project Structure](#project-structure)
- [Configuration Reference](#configuration-reference)
- [Known Limitations](#known-limitations)

---

## Overview

SecureShop is a Flask + SQLite e-commerce application built in two phases for CET431:

| Phase | Purpose |
|-------|---------|
| **Phase 1** | Build the vulnerable application and document the attack surface |
| **Phase 2** | Harden the application — fix 21 findings, verify with 20 automated attack scripts |

Every fix has an automated regression test. Every attack script verifies the defence holds against a live running instance with real data, not just an empty database.

---

## Architecture

```
┌─────────────────────────────────────────────────┐
│                   Browser                        │
└───────────────────────┬─────────────────────────┘
                        │ HTTP
┌───────────────────────▼─────────────────────────┐
│              Flask Application                   │
│  ┌──────────┐ ┌──────────┐ ┌───────────────────┐│
│  │   auth   │ │   shop   │ │  account / admin  ││
│  │blueprint │ │blueprint │ │    blueprints     ││
│  └──────────┘ └──────────┘ └───────────────────┘│
│  ┌─────────────────────────────────────────────┐│
│  │  security.py — rate limiter, password policy ││
│  │               coupon issuance               ││
│  └─────────────────────────────────────────────┘│
│  ┌─────────────────────────────────────────────┐│
│  │      SQLAlchemy ORM  ←→  SQLite DB           ││
│  └─────────────────────────────────────────────┘│
└─────────────────────────────────────────────────┘
```

---

## Features

### Store
- Product catalog with search, category filtering, and pagination
- Per-user shopping cart with inventory enforcement
- Checkout with store credit, discount coupons, and atomic stock decrement
- Full order history per customer

### Accounts
- Registration, login, logout, profile management
- Password change (requires current password)
- Email change (requires current password)
- My Coupons wallet — shows issued and used coupons

### Coupons
| Code | Discount | Type | Issued To |
|------|----------|------|-----------|
| `SIGNUP30` | 30% (max $100) | Private | Issued once at registration |
| `WELCOME10` | 10% (max $100) | Private | Issued once at first sign-in |
| `NEWSLETTER15` | 15% (max $50) | Public | Any signed-in customer |

- Private coupons only work for the account they were issued to — codes cannot be shared
- Each coupon is single-use per account, enforced by a database unique constraint
- Coupon issuance is idempotent: signing out and back in cannot mint a second coupon

### Admin Dashboard
- Product and coupon management (create, edit, deactivate)
- User management with admin promotion / demotion guard
- Last administrator cannot be demoted (prevents lockout)

---

## Security Hardening

### Authentication & Sessions
- **Server-side session tokens** — every sign-in writes a `SessionToken` row; logout revokes it; a cookie copied before logout is rejected on the next request
- **"Remember me" removed** — a persistent cookie cannot be revoked at logout
- **5 login attempts per account per 15 minutes** before a temporary block; 60 per address per 15 minutes to allow automated testing without tripping the per-account guard
- **Constant-time password check** via Werkzeug's `check_password_hash`

### Password Policy
Enforced on every new or changed password:
- 12–128 characters
- At least 3 of: lowercase, uppercase, digits, symbols
- At least 6 distinct characters
- Not in the common-password blocklist
- No common fragments (`password`, `qwerty`, `123456`, …)
- Must not contain the username or email name

### CSRF & Input Validation
- **Flask-WTF** validates CSRF tokens on every state-changing POST
- **WTForms** validates all form fields server-side; client-supplied prices, totals and discounts are ignored — the server recalculates everything
- **SQLAlchemy ORM** for all queries; no string interpolation into SQL
- **Jinja2 autoescaping** enabled with no `| safe` overrides

### Transport & Headers
| Header | Value |
|--------|-------|
| `Content-Security-Policy` | `default-src 'self'`; no inline scripts or eval |
| `X-Frame-Options` | `DENY` |
| `X-Content-Type-Options` | `nosniff` |
| `Referrer-Policy` | `strict-origin-when-cross-origin` |
| `Permissions-Policy` | camera, microphone, geolocation all off |
| `Cache-Control` | `no-store, private` on authenticated pages |
| `Server` | `SecureShop` (framework version removed) |
| `Strict-Transport-Security` | Sent when behind HTTPS with `TRUST_PROXY_HEADERS=true` |

### Concurrency
Checkout runs inside a single transaction using conditional `UPDATE` statements:
- Cart claimed with `DELETE … WHERE user_id = :id` (checked for exactly 1 row)
- Credit debited with `UPDATE … WHERE store_credit >= :total`
- Stock decremented with `UPDATE … WHERE stock >= :qty`

Six parallel checkout requests produce one order. No double-spend, no oversell.

### Rate Limiting

| Endpoint | Limit |
|----------|-------|
| Login (per address) | 60 / 15 min |
| Login (per account) | 5 / 15 min |
| Registration | 10 / hour per address |
| Coupon entry | 10 / min per account |
| Newsletter signup | 5 / hour per address |
| Checkout | 30 / min per account |

> The limiter is in-process. A multi-worker deployment needs a shared store (Redis) or edge-level rate limiting.

### Additional Controls
- Login redirects validated against current host (open-redirect prevention)
- `MAX_CONTENT_LENGTH = 1 MB` with a clean 413 page
- `FLASK_DEBUG` refused when binding to a non-loopback address
- Plain error pages (400 / 403 / 404 / 413 / 429 / 500) — no stack traces leaked
- Admin delete actions deactivate records rather than hard-delete, preserving order history

---

## Getting Started

**Requirements:** Python 3.10 or newer.

```powershell
# 1. Clone and enter the project
git clone https://github.com/<your-username>/SecureShop.git
cd SecureShop

# 2. Create and activate a virtual environment
py -m venv .venv
.venv\Scripts\Activate.ps1

# 3. Install dependencies
pip install -r requirements.txt

# 4. Run
python run.py
```

Open **http://127.0.0.1:5000** in your browser.

On first run the app creates the SQLite database, seeds the product catalogue, and prints the demo admin credentials to the console.

### Bootstrap a production administrator

For a real deployment, use environment variables on the first trusted run instead of the demo account:

```powershell
$env:BOOTSTRAP_ADMIN_USERNAME = 'shopadmin'
$env:BOOTSTRAP_ADMIN_EMAIL    = 'admin@example.com'
$env:BOOTSTRAP_ADMIN_PASSWORD = '<your-long-random-password>'
python run.py
```

This creates an admin account only when none exists. Clear the variables after the first launch, and set `SECURESHOP_DEMO_ADMIN=0` to disable the demo account entirely.

### Run the regression tests

```powershell
python -m unittest discover -s tests -v
```

22 tests covering CSRF, session security, coupon logic, password policy, and concurrency edge cases.

---

## Demo Credentials

> ⚠️ **For course demonstration only.** Remove before any real deployment.

| Role | Username | Password |
|------|----------|----------|
| Administrator | `admin` | `Admin1234` |

The account is created automatically on every startup. It starts with \$1,000 store credit and a grant for every coupon in the catalogue. To disable it:

```powershell
$env:SECURESHOP_DEMO_ADMIN = '0'
python run.py
```

To reset the account without starting the server:

```powershell
python seed_admin.py
```

---

## Running the Attack Suite

The `audit/attacks/` folder contains 20 attack scripts — one per finding — mapped to the course labs.

```powershell
# Start the app first (leave it running)
python run.py

# Run a single attack in a second terminal
python audit/attacks/lab1_price_tampering.py

# Run all 20 attacks in sequence
python audit/attacks/run_all.py

# Run all 20 unattended (no prompts, use defaults)
python audit/attacks/run_all.py --no-ask
```

Each script asks which target values to use; pressing Enter accepts the defaults shown in brackets.

### Attack Script Reference

| Script | Lab | What it tests |
|--------|-----|---------------|
| `lab1_price_tampering.py` | 1 | Client-supplied price, total, discount, negative quantity |
| `lab2_coupon_stacking.py` | 2.1 | Two coupons on one order, coupon re-use after redemption |
| `lab2_email_truncation.py` | 2.2 | Overlong email / username, `@dontwannacry.com` role trick |
| `lab2_content_discovery.py` | 2.2 | 22 paths: `/admin`, backups, DB file, `.git`, `/console` |
| `lab2_workflow_validation.py` | 2.3 | Replaying place-order, calling confirmation directly, empty cart |
| `lab3_cookie_tampering.py` | 3.1 | Forged session cookie, `is_admin` cookie injection |
| `lab3_brute_force.py` | 3.1 | 12 wrong passwords, 2FA endpoint enumeration |
| `lab5_xss.py` | 5 | Reflected XSS in search, stored XSS in profile / product |
| `lab5_directory_traversal.py` | 5 | 8 traversal variants against the static route |
| `lab5_privilege_escalation.py` | 5 / 7 | Normal user on admin pages, mass assignment, self-demotion |
| `sql_injection.py` | 9 | Search, login, coupon, product ID, leaked SQL errors |
| `csrf.py` | 5 | Forged cross-origin profile update, GET-based state change |
| `idor.py` | 5 / 7 | Another customer's order and cart, sequential order ID walk |
| `checkout_race.py` | A1 | 6 parallel checkouts — credit, stock, order count |
| `account_enumeration.py` | A4 | Does registration reveal which field collided |
| `weak_passwords.py` | A8 | 4 weak passwords, 1 strong control |
| `security_headers.py` | 9 | 5 response headers, Server banner, `/console`, tracebacks |
| `cookie_flags.py` | 9 | HttpOnly, SameSite, Secure, session survival after logout |
| `http_methods.py` | 9 | TRACE, PUT, DELETE, PATCH, OPTIONS |
| `open_redirect.py` | 5 | 6 `next=` bypass attempts, 1 valid local redirect |

### Verdicts

| Verdict | Meaning |
|---------|---------|
| `BLOCKED` | Attack attempted and failed — defence holds |
| `FINDING` | Attack succeeded — vulnerability present |
| `INFO` | Neutral observation (e.g. HSTS only applies over HTTPS) |

Exit code `0` = all BLOCKED. Exit code `1` = at least one FINDING.

### CLI Flags

| Flag | Effect |
|------|--------|
| `--port 5001` | Target a different port |
| `--base-url http://host:5000` | Target a different host |
| `--db-path path/to.db` | Use a different database file |
| `--isolated` | Spin up a throwaway app instance; ignore the running one |
| `--keep-data` | Leave test accounts after the run (default: cleaned up) |
| `--no-evidence` | Skip writing `audit/evidence/<script>.json` |
| `--yes` | Accept all defaults without prompting |
| `--no-ask` | *(run_all only)* Pass `--yes` to every script |

> If a script exits with **429**, the sign-in rate limiter triggered. Restart the app (counters are in-process) or wait 15 minutes, then re-run. `run_all.py` runs `lab3_brute_force.py` last because it deliberately exhausts the sign-in budget.

---

## Project Structure

```
SecureShop/
├── app/
│   ├── routes/
│   │   ├── auth.py          # Registration, login, logout
│   │   ├── shop.py          # Catalog, cart, checkout
│   │   ├── account.py       # Profile, orders, coupons, password
│   │   └── admin.py         # Admin dashboard
│   ├── templates/           # Jinja2 server-rendered pages
│   ├── static/js/app.js     # Confirm-dialog helper (CSP: no inline JS)
│   ├── forms.py             # WTForms — validation + CSRF
│   ├── models.py            # SQLAlchemy models
│   ├── security.py          # Rate limiter, password policy, coupon issuance
│   ├── demo_admin.py        # Course-demo admin account (disable in production)
│   └── __init__.py          # App factory, blueprints, security middleware
├── audit/
│   ├── attacks/             # 20 attack scripts + run_all.py
│   └── evidence/            # JSON evidence from the last full run
├── docs/
│   ├── Report1_Attack_Report.pdf
│   └── Report2_Defence_Report.pdf
├── tests/                   # 22 regression tests
├── config.py                # All configuration and env-var bindings
├── run.py                   # Development entry point
├── server.py                # Custom request handler (strips Server version)
├── seed_admin.py            # Reset demo admin without starting the server
└── requirements.txt
```

---

## Configuration Reference

All settings live in `config.py` and can be overridden with environment variables.

| Variable | Default | Description |
|----------|---------|-------------|
| `SECRET_KEY` | Auto-generated to `instance/.secret_key` | Flask signing key — set explicitly for deployment |
| `DATABASE_URL` | `sqlite:///instance/secureshop.db` | SQLAlchemy connection string |
| `SESSION_COOKIE_SECURE` | `false` | Set `true` when served over HTTPS |
| `TRUST_PROXY_HEADERS` | `false` | Set `true` behind a TLS-terminating reverse proxy |
| `SECURESHOP_DEMO_ADMIN` | `1` | Set `0` to disable the demo admin account |
| `BOOTSTRAP_ADMIN_USERNAME` | — | Username for the first real admin (first run only) |
| `BOOTSTRAP_ADMIN_EMAIL` | — | Email for the first real admin |
| `BOOTSTRAP_ADMIN_PASSWORD` | — | Password (≥ 12 chars) for the first real admin |
| `FLASK_DEBUG` | `false` | Debug mode — only allowed on loopback |

---

## Known Limitations

| Area | Limitation |
|------|-----------|
| **Money** | Stored as SQLite `FLOAT`. Totals are rounded at every boundary, but production should use integer cents or `NUMERIC`. |
| **Rate limiter** | Counters live in process memory. A multi-worker deployment needs Redis or edge-level limiting. |
| **Migrations** | `db.create_all()` with one manual `ALTER TABLE`. Anything larger needs Alembic. |
| **Email verification** | No real email is sent. Store credit means registration is not cost-free in a real deployment. |
| **Payments** | Store credit is a demo mechanism — not a payment processor. |
| **Demo admin** | Known credentials shipped in source. Must be disabled (`SECURESHOP_DEMO_ADMIN=0`) before any real use. |

---

## Documentation

| File | Contents |
|------|---------|
| `docs/Report1_Attack_Report.pdf` | 25-page attack report: 20 scripts × (request, command, result, verdict) |
| `docs/Report2_Defence_Report.pdf` | 29-page defence report: each finding × (what changed, file, function, script output) |
| `audit/attacks/README.md` | Full CLI reference for the attack scripts |
| `audit/evidence/` | JSON evidence from the last full run |

---

<div align="center">

Built for **CET431 — Software Security** · Flask · SQLAlchemy · SQLite

</div>
