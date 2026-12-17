<div align="center">

# </> Vryleon CodeGuard

**Precision Bug Detection, Root-Cause Forensics, Automated Code Hardening & 24/7 Edge Protection**

[![Live Platform](https://img.shields.io/badge/Live-vryleoncodeguard.cloud-10b981?style=for-the-badge)](https://www.vryleoncodeguard.cloud)
[![Edge Protection](https://img.shields.io/badge/Edge%20Protection-24%2F7%20Active-0ea5e9?style=for-the-badge)](https://www.vryleoncodeguard.cloud)
[![Telemetry](https://img.shields.io/badge/Telemetry-Zero--Leak%20HMAC-6366f1?style=for-the-badge)](https://www.vryleoncodeguard.cloud)
[![Status](https://img.shields.io/badge/Production-Ready-22c55e?style=for-the-badge)](https://www.vryleoncodeguard.cloud)

[Explore Live App](https://www.vryleoncodeguard.cloud) · [Screenshots](#screenshots) · [Core Capabilities](#core-capabilities--functions) · [How It Works](#how-it-works-forensic-workflow) · [What It Detects](#what-it-detects) · [Full System Architecture](#full-system-architecture--functions) · [Repository Notice](#repository-notice)

</div>

---

## Overview

**Vryleon CodeGuard** is a production-ready code diagnostics and application security platform engineered to **hunt hidden bugs, diagnose complex logic flaws, expose chained vulnerabilities, and generate surgical, production-ready patches**.

Unlike surface-level linters that only flag syntax warnings or style issues, **Vryleon CodeGuard** traces execution paths end-to-end—from incoming HTTP payloads and authentication guards down to database transactions and third-party API calls. It bridges the gap between **deep source-code forensics** and **autonomous 24/7 Edge defense**, built with zero simulated metrics and strict privacy-by-design principles.

---

## Screenshots

<p align="center">
  <img src="./IMG_0456.jpeg" alt="Vryleon CodeGuard Landing Page" width="48%" />
  &nbsp;
  <img src="./IMG_0457.jpeg" alt="Vryleon CodeGuard Main Interface" width="48%" />
</p>

| Landing Page & Active Protection | Main Audit Interface (`Remark Skill Engine`) |
| :--- | :--- |
| Clean overview with `Active Protection`, `Leak Filtered` status, and multilingual toggle (`EN` / `ID`). | Interactive forensic workspace ready to dissect bugs, build architecture, and audit security. |

### Live Forensic Audit Demo (Race Condition & Missing Validation)

<p align="center">
  <img src="./IMG_0463.jpeg" alt="Vulnerable Voucher Endpoint Input" width="31%" />
  &nbsp;
  <img src="./IMG_0464.jpeg" alt="Root-Cause Tracing Output" width="31%" />
  &nbsp;
  <img src="./IMG_0465.jpeg" alt="Surgical Patch with Zod Validation" width="31%" />
</p>

| 1. Code Input (Vulnerable) | 2. Root-Cause Tracing (`[CRITICAL]`) | 3. Surgical Patch (`Production-Ready`) |
| :--- | :--- | :--- |
| Non-atomic voucher claim endpoint susceptible to parallel TOCTOU/race conditions. | Traces data flow (`Entry Point → Business Logic → Sink`) using `remark:diagnosing-bugs` + `remark:security-hardening`. | Generates minimal, zero-regression fix enforcing strict `Zod` schema validation and atomic transactions. |

---

## Core Capabilities & Functions

| Capability | Technical Function | Why It Matters |
| :--- | :--- | :--- |
| **Root-Cause Tracing** | Traces data flow from entry points (`req.body`, query params, headers) through business logic down to database writes and external service calls. | Eliminates guesswork by pinpointing the exact line and architectural flaw causing a bug or exploit. |
| **Surgical Patches** | Generates clean, minimal, copy-paste-ready production fixes tailored to your stack (e.g., strict `Zod` schema validation, atomic `$transaction` locks, `crypto.timingSafeEqual`, explicit error boundaries). | Fixes the root cause immediately without rewriting unrelated code or breaking existing business logic. |
| **Chained Vulnerability Forensics** | Correlates multiple seemingly minor issues into full real-world exploit chains (e.g., *Missing Schema Validation + Race Condition/TOCTOU + Weak HMAC Fallback*). | Reveals how attackers actually chain flaws together to bypass controls or drain resources. |
| **Severity Prioritization** | Classifies every finding cleanly into `[CRITICAL]`, `[HIGH]`, `[MEDIUM]`, and `[LOW]` with clear technical impact explanations. | Helps engineers fix the highest-risk production threats first. |
| **Exportable Forensic Reports (`.md`)** | Compiles structured Markdown audit reports complete with findings, attack scenarios, and patched code blocks. | Ready to attach directly to GitHub Pull Requests, internal code reviews, team docs, or client deliverables. |
| **24/7 Active Edge Firewall** | Autonomous Edge-level middleware intercepting malicious probes (XSS, SQLi, path traversal, credential/env scanners) with `403 Forbidden` responses. | Stops automated scanners and injection attempts before they ever touch your application logic or database. |
| **HMAC-SHA256 Signed Telemetry** | Verifies every security event reported from the Edge using timing-safe cryptographic signatures and replay protection. | Guarantees real-live dashboard and badge metrics cannot be spoofed or forged. |

---

## How It Works (Forensic Workflow)

Every code snippet submitted to **Vryleon CodeGuard** passes through a structured 4-step diagnostic workflow designed to mirror a Senior Application Security Engineer's review process:

1. **Entry-Point & Data-Flow Mapping** — Identifies all untrusted inputs, authentication boundaries, state mutations, and external API calls inside the submitted code.
2. **Root-Cause & Chained Exploit Analysis** — Tests logic paths against concurrency bugs, type juggling, missing cryptographic checks, access-control gaps, and OWASP Top 10 vectors.
3. **Surgical Patch Synthesis** — Produces hardened, drop-in replacement code following production best practices (atomic transactions, strict runtime validation, safe crypto comparisons, fail-closed secret enforcement, and explicit timeouts).
4. **Structured Forensic Reporting** — Outputs a clean, readable breakdown with transparent elapsed timing and one-click **`.md` report export**.

---

## What It Detects

* **Concurrency & State Integrity Bugs:** Race Conditions & TOCTOU, non-atomic financial/state operations (`$transaction`), and unreliable in-memory `Set`/`Map` caches in distributed/serverless apps.
* **Input, Type & Logic Bypasses:** Missing runtime schema validation (`Zod`/`Joi`), negative/NaN/Infinity numeric bypasses, type juggling, and unsafe fallback values.
* **Cryptographic & Authentication Flaws:** Hardcoded fallback secrets (`|| 'default-secret'`), timing side-channel string comparisons (`===` / `!==`), and replayable/cross-user tokens.
* **OWASP Top 10 & Web Risks:** SQL Injection, XSS, Command Injection, SSTI, IDOR, SSRF, Path Traversal (`../`), and sensitive file exposure (`/.env`, `/.git`).

---

## Edge Protection & Zero-Leak Telemetry

* **24/7 Active Edge Protection:** Lightweight Edge middleware inspects incoming URLs and query parameters globally, blocking malicious probes (`403 Forbidden`) with minimal latency.
* **Zero Simulated Metrics:** Every counter, status badge, `Last Check` timestamp (`WIB`), and threat visualization reflects real, live Edge events—no fake counters or synthetic traffic.
* **Zero-Leak Privacy by Design:** Records only anonymized metadata (attack category, country code, timestamp, source domain). **No raw visitor IP addresses or personal user data are ever stored or logged.**

---

## Full System Architecture & Functions

### 1. Cloudflare (DNS-Only Mode)
- **Function:** Acts as the authoritative DNS manager, routing `vryleoncodeguard.cloud` directly to Vercel's Edge network with low latency and zero double-proxy overhead.

### 2. Vercel Edge Network + `middleware.ts` (24/7 Active Edge Protection)
- **Function:** Serves as an always-on 24/7 frontline firewall. Vercel handles automated DDoS and bot mitigation, while `middleware.ts` intercepts and blocks (`403 Forbidden`) real attack patterns—including XSS, SQL Injection, Path Traversal, and credential/env scanners (`/.env`, `/.git`)—before traffic reaches application logic.

### 3. `/api/guard/ingest` & `/api/guard/status` (HMAC Cryptographic Telemetry)
- **Function:** Powers real-live security event ingestion and status reporting. Every block event from the Edge must be signed with **HMAC-SHA256** (timing-safe with replay protection) to prevent spoofing, while strictly enforcing **Zero-Leak Privacy** (no raw visitor IP addresses or personal data stored).

### 4. Grade A/A+ Security Headers (`next.config.js` / `next.config.mjs`)
- **Function:** Hardens browser behavior against common client-side threats (clickjacking, MIME-sniffing, and HTTP downgrade attacks) using industry-standard headers: `Strict-Transport-Security`, `X-Content-Type-Options`, `X-Frame-Options`, `Referrer-Policy`, and `Permissions-Policy`.

### 5. `<VryleonGuardBadge/>` & `<VryleonThreatGlobe/>` (Real-Live Visualization)
- **`<VryleonGuardBadge/>`:** Minimalist emerald footer badge displaying `24/7 ACTIVE` status, 24-hour blocked threat count, and live `Last Check` timestamp (`WIB`).
- **`<VryleonThreatGlobe/>`:** Interactive global threat visualization mapping anonymized origin countries of real attacks blocked by the Edge Firewall.

### 6. Forensic Code Audit Engine (4 Diagnostic Protocols)
- **Root-Cause Tracing:** Traces data flow from entry point to database to pinpoint exact bugs and security flaws.
- **Chained Vulnerability Detection:** Connects multiple smaller flaws into full real-world exploit chains (e.g., *Race Condition/TOCTOU + Missing Schema Validation + Weak HMAC Fallback*).
- **Severity Prioritization:** Classifies findings cleanly by risk level (`[CRITICAL]`, `[HIGH]`, `[MEDIUM]`, `[LOW]`).
- **Surgical Patch Synthesis:** Produces clean, minimal, production-ready fixes (`Zod` validation, atomic `$transaction` locks, `crypto.timingSafeEqual`, and fail-closed secret handling).

### 7. Multi-Model AI Cascade & Elapsed Timer
- **Function:** Keeps deep code audits resilient and responsive without stalling on complex snippets, paired with a transparent real-time **Elapsed Timer**.

### 8. Export `.md` Reports
- **Function:** Downloads the complete audit output—root-cause analysis, exploit scenarios, and surgical patches—as a cleanly formatted Markdown (`.md`) file ready for GitHub Pull Requests, team documentation, or client deliverables.

### 9. Multi-Site Ecosystem (`Protected by Vryleon Guard`)
- **Function:** Allows external web applications and client projects to connect directly to the `vryleoncodeguard.cloud` monitoring hub via `middleware.ts`, `VRYLEON_GUARD_SECRET`, and the live `<VryleonGuardBadge/>`.

---

## Repository Notice

This repository serves as the **official public showcase, technical overview, and documentation hub** for **Vryleon CodeGuard**.

To preserve platform integrity, prevent firewall bypass research, and protect intellectual property, the core engine source code, diagnostic protocols, API routes, and Edge middleware rules are intentionally maintained in a **private repository**.

---

## Creator

Designed, architected, and engineered by **Juan Leonardo Manuho**  
*Part of **Vryleon Studio***

* **Official Platform:** [https://www.vryleoncodeguard.cloud](https://www.vryleoncodeguard.cloud)
