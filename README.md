# ZixInvoice

**ZixInvoice** is a full-stack invoice generator SaaS built with **Next.js (App Router) + Tailwind CSS**, **Node.js + Express + TypeScript (strict)**, and **MongoDB (Mongoose)**.

## Architecture & Repository Layout

```
zixinvoice/
├── backend/              # Express + TypeScript API, Mongoose models, Playwright PDF
│   ├── src/
│   │   ├── config/       # Zod env, DB, Winston logger, plans (F10), currencies, templates
│   │   ├── middleware/   # requireAuth, validate, planGuard, mongoSanitize, errorHandler
│   │   ├── modules/      # auth, users, invoices, counters, billing, contact, meta
│   │   ├── services/     # email.service.ts, pdf.service.ts, cron.service.ts
│   │   ├── templates/    # XSS/SSRF-safe HTML templates for PDF generation
│   │   └── utils/        # jwt, ownershipCheck (404), tokenCompare, money, htmlEscape
│   ├── postman/          # collection.json & environment.json
│   └── .env.example
├── frontend/             # Next.js 16 + React 19 + Tailwind CSS v4 + TanStack Query
│   ├── src/
│   │   ├── app/          # (marketing)/, (auth)/, app/ (dashboard, editor, trash, settings, billing)
│   │   ├── auth/         # AuthProvider, RequireAuth, in-memory tokenStore
│   │   ├── components/   # ui, marketing, invoice-editor, signature-pad
│   │   ├── features/     # invoices API client & types
│   │   └── lib/          # env, axios refresh interceptor, money.ts, plans.ts
│   └── .env.example
├── docs/
│   ├── PRD.md
│   └── API.md
└── .github/workflows/ci.yml
```

## Quick Start

### 1. Backend
```bash
cd backend
cp .env.example .env
# Update MONGODB_URI, JWT_ACCESS_SECRET, and JWT_REFRESH_SECRET (distinct >= 32 chars)
npm install
npm run dev
```

### 2. Frontend
```bash
cd frontend
cp .env.example .env.local
npm install
npm run dev
```

## Verification & CI Steps

### Backend
```bash
cd backend
npm ci
npm run lint
npm run typecheck
npm test
npm audit --audit-level=high
```

### Frontend
```bash
cd frontend
npm ci
npm run lint
npm run typecheck
npm test
npm run build
npm audit --audit-level=high
```

## Key Security & Design Highlights

- **Auth (F1):** Email + password only; expiring single-use verification tokens; 5-attempt lockout (15m); in-memory access JWT (15m) + rotating hashed refresh token (7d, `HttpOnly; Secure; SameSite=Strict`); reuse detection revokes all user sessions.
- **Data Integrity (F6/F7):** Amounts stored in integer minor units with ISO 4217 decimals (`0`, `2`, `3`), server-side half-up rounding, atomic `$inc` per-user invoice counter, draft-only number editing, locked published invoices, never-reused numbers, 30-day `purgeAt` TTL Trash recovery.
- **Plan Enforcement (F10):** Single-source-of-truth plan matrix (`Free Forever` vs `$6 Plan`) enforced server-side via `planGuard`.
- **PDF Safety:** Headless Chromium renders HTML templates with strict HTML escaping, inline raster image validation, and external network request blocking (except Google Fonts) to eliminate XSS and SSRF risks.
