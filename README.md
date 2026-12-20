# SecurePAY

### CY-351 Web Application Security Project — Digital Wallet & P2P Payment Platform

- **Course:** CY-351 Web Application Security | Fall 2026 | NCSA
- **Project Type:** Complex Computing Problem — Build → Exploit → Harden → Defend
- **Team:** Hoor-ul-Ein Soomro (231315) · Marryum Afzaal (233100)
- **Repository:** [hurrainjhl/SecurePAY](https://github.com/hurrainjhl/SecurePAY)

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

The project is delivered in two application configurations:
- **`vulnerable`** — an intentionally vulnerable fintech app used for exploitation and findings evidence.
- **`hardened`** — the same application with code-level mitigations and attack-failure evidence.

> Branch availability depends on the repository remote. This repository currently publishes the documentation from `main`; application branches referenced by the submitted reports should be preserved on the project repository.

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
| `main` | Project documentation and submitted phase PDFs | Active |
| `vulnerable` | Intentionally vulnerable application and exploitation evidence | Reported for Phase 2 |
| `hardened` | Security-fixed application and mitigation evidence | Reported for Phase 3 |

---

## Phase 2 Findings

| ID | Category | Description |
|----|----------|-------------|
| F1 | API-specific / mass assignment | Registration accepts `role` and allows privilege escalation |
| F2 | Broken access control (vertical) | Normal users can access `/api/admin/users` |
| F3 | Broken access control (horizontal) | `/api/accounts/:id` exposes account data without ownership checks |
| F4 | Injection | Transaction search concatenates user input into SQL |
| F5 | Business logic | Negative transfer amounts are accepted |
| F6 | CSRF | Account freezing is performed by a state-changing GET request |
| F7 | Stored XSS | Audit-log input is rendered in the dashboard without encoding |
| **CHAIN** | Multi-step | F1 → F2 → F6 → F7 demonstrates escalation through stored XSS |

---

## Phase Documents

- [Phase 0 — Scope Pack](./docs/phase0-scope-pack.pdf)
- [Phase 1 — Attack-Surface Mapping & Threat Model](./docs/PHASE%201.pdf)
- [Phase 2 — Findings Log & Exploitation Evidence](./docs/PHASE2.pdf)
- [Phase 3 — Hardened Version](./docs/Phase%203.pdf)

## Phase 3 Hardening

The hardened implementation applies:
- Server-side registration field allowlisting and forced customer roles.
- Admin-role middleware for administrative routes.
- Account ownership checks for object-level authorization.
- Parameterized SQL queries for transaction search.
- Positive-amount validation for financial transfers.
- A CSRF-protected POST request for account freezing.
- Output encoding for audit-log values.
- Restricted KYC file types and size limits.

The Phase 3 report identifies these residual risks:
- A JWT theft window of up to one hour until token expiry.
- No login rate limiting, leaving brute-force risk requiring future mitigation.

---

## Ethics & Originality

This project is the original work of the team. It is **not** based on DVWA,
OWASP Juice Shop, WebGoat, Mutillidae, bWAPP, or any similar public
intentionally-vulnerable application.

All testing is conducted **only against local instances**. No third-party
production systems are tested. All data is fictitious.

