# Dedi Kusniadi — Senior Frontend Engineer

**13+ Years in Software Dev | 6+ Years Focus Frontend | Ex-Axiata Digital Labs (Aug 2020 - Mar 2026)**

I help enterprise teams fix slow maps, heavy dashboards, and confusing portals — without rewriting everything.
From API to UI. And secure wallets.

**Core:** React / Next.js / TypeScript / NestJS / PostgreSQL

📍 Bandung → Open Remote | 🚀 Available Immediately
🔗 Portfolio: https://www.dedikusniadi.my.id/ | LinkedIn: https://www.linkedin.com/in/dedi-kusniadi | ✉️ dedikusniadi.bisnis@gmail.com

---

### Now

**Independent Frontend Engineer — Mar 2026 - Present**
R&D: Logistics performance + SentinelPay secure wallet.
Enterprise work before this is under NDA — code and screens cannot be shared.

---

### What I Do

I help teams stuck with:

- **Maps & tables lagging 30s+** → I ship <1s for 2000+ concurrent dispatchers
- **Dashboards dying on low-end tablets** → LCP 8.1s → 2.4s
- **Design systems creating bugs** → 35% bugs/sprint → token-based system (A11y 62 → 95)
- **Wallets that can't be audited** → Append-only double-entry ledger, balance always derived

---

### 🚀 Featured Work — Clickable Proof

> Enterprise code is private under NDA and lives in the company's GitLab.
> These below are personal R&D / rebuilds I own and can demo. No company code is shared here.

| Project | Problem | Result | Links |
| --- | --- | --- | --- |
| **Logistics Tracking** | Map lag 30s on warehouse tablets | 30s → <1s | [Demo](https://www.dedikusniadi.my.id/) · [FE Code](https://github.com/dedikusniadi2026/logistics-tracking-fe) · [BE Code](https://github.com/dedikusniadi2026/logistics-tracking-be) |
| **SentinelPay** | Balance editable = impossible to audit | Double-entry ledger, balance always derived | [Demo](https://www.dedikusniadi.my.id/) · [Code](https://github.com/dedikusniadi2026/SentinelPay-) |

**SentinelPay** is my personal R&D, not company work.
IDR & USD wallets, transfers, and readable history where every movement posts to an append-only double-entry journal, so balance is always derived — never edited.

**Security — NestJS, OWASP Top 10 hardened:**
Idempotency-Key, DB transaction + row lock, JWT + RBAC, TOTP MFA, HttpOnly cookie (no localStorage), Helmet CSP/HSTS, DTO validation, Redis rate limiting, audit log.

**How to review Logistics in 30 seconds:** FE: `src/store/trackingStore.ts` → `src/modules/tracking/useTrackingSocket.ts` → `src/modules/map/MapView.tsx` BE: `src/tracking/tracking.gateway.ts` → `src/parcels/parcels.service.ts`

**How to review SentinelPay in 30 seconds:** API: `apps/api/src/ledger/` → `apps/api/src/transactions/` → `apps/api/src/auth/` Web: `apps/web/src/features/wallets/` → `apps/web/src/features/transactions/`

---

### 🛠 Stack

**Frontend Core:** `React` `Next.js` `TypeScript` `Zustand` `Tailwind`
**Backend & Security:** `NestJS` `PostgreSQL` `TypeORM` `Redis` `JWT` `Docker`
**Performance:** `Web Workers` `WebSocket` `Leaflet` `TanStack Query`
**Also:** `Angular` `Go` `Vue`

---

### 🏆 Verified

- HackerRank React — Gold Badge (5/5 Stars) | Rank 1 | 10/10 Challenges
- Profile: https://www.hackerrank.com/profile/dedikusniadi_bil

---

### 📫 Open For

Senior / Lead Frontend Engineer (Remote) — Frontend Performance + Secure Full-Stack with NestJS
Frontend Performance Audit / Slow Dashboard Rescue / Secure Wallet / Design System Setup

**For HRD / Hiring Manager:** This profile shows how I think: Problem → What didn't work → Fix → Result with metrics. I can walk through Logistics FE + BE and SentinelPay security in 15 min interview.
