# -SecurePAY

### CY-351 Web Application Security Project — Digital Wallet & P2P Payment Platform

-**Course:** CY-351 Web Application Security | Fall 2026 | NCSA
-**Project Type:** Complex Computing Problem — Build → Exploit → Harden → Defend
-**Team:** Marryum Afzaal(233100) · Hoor-ul-Ein Soomro(231315)

---

This application is **deliberately insecure** for educational purposes.
It must **NEVER** be deployed to a public-facing server or used with real data.
Run only in isolated local/lab environments.

---

## Project Overview

SecurePAY is a digital wallet and peer-to-peer payment platform built as the
culminating complex computing problem for CY-351 (Web Application Security,
Fall 2026, National Cyber Security Academy).

The project demonstrates the full security lifecycle:
**Build → Exploit → Harden → Defend**

Two complete versions of the same application exist as separate branches:
- **`vulnerable`** — a realistic fintech app with 12 deliberately introduced, documented security flaws spanning every required category.
- **`hardened`** — the same app after proper mitigations, where every demonstrated attack fails or is reduced to justified residual risk.

---

## Domain & Architecture

**Domain:** Fintech / Digital Wallet & Peer-to-Peer Payment Service
**Roles:** Customer · Merchant · Auditor · Admin
**Modules:** Auth & Identity · Wallet · Transfer Workflow · Merchant Portal · Admin Console · Audit & Logging · File Upload (KYC)

---

## Technology Stack

| Layer | Technology |
|-------|------------|
| Backend | Node.js 20 + Express 4 |
| Frontend | React 18 (Vite) |
| Database | PostgreSQL 16 |
| Auth | JWT (access + refresh) + bcrypt |
| File Upload | multer |
| Containerization | Docker Compose |
| Version Control | Git + GitHub (private) |

---

## Branches

| Branch | Purpose | Status |
|--------|---------|--------|
| `main` | Documentation, Scope Pack, README only |  Active |
| `vulnerable` | Complete intentionally-vulnerable application |  Phase 2 |
| `hardened` | Security-fixed version |  Phase 3 |

---

## Planned Vulnerabilities 

| ID | Category | Description |
|----|----------|-------------|
| F1 | Auth/session | Weak JWT secret + no algorithm validation |
| F2 | Broken access control (horizontal) | IDOR on `/api/accounts/:id` |
| F3 | Broken access control (vertical) | Missing function-level auth on `/api/admin/users` |
| F4 | Broken access control (context) | Transfer initiator can self-approve |
| F5 | Injection | SQLi in transaction filter |
| F6 | XSS | Stored XSS in merchant payment-request notes |
| F7 | CSRF | No CSRF token on admin freeze |
| F8 | CORS | Wildcard origin with credentials |
| F9 | File upload | Unrestricted KYC upload + path traversal |
| F10 | Business logic | Negative-amount transfer + double-approval race |
| F11 | API-specific (mass assignment) | `role` accepted on registration |
| F12 | API-specific (rate limiting) | No rate limit on auth/transfer |
| **CHAIN** | Multi-step | F11 → F3 → F7 (full system compromise) |

---

## Phase Documents

- [Phase 0 — Scope Pack](./docs/phase0-scope-pack.pdf)

---

## Ethics & Originality

This project is the original work of the team. It is **not** based on DVWA,
OWASP Juice Shop, WebGoat, Mutillidae, bWAPP, or any similar public
intentionally-vulnerable application.

All testing is conducted **only against local instances**. No third-party
production systems are tested. All data is fictitious.

