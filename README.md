# Shashwat Hospital — Orthopaedic & Surgical Healthcare Platform

<p align="center">
  <strong>Full-Stack Patient-First Healthcare Web Platform for Shashwat Hospital, Nerul, Navi Mumbai</strong><br />
  Built with Next.js 14 (App Router), React 18, TypeScript, Tailwind CSS, and Supabase PostgreSQL.
</p>

<p align="center">
  <img alt="Next.js" src="https://img.shields.io/badge/Next.js-14.2.15-000000?style=flat-square&logo=next.js" />
  <img alt="React" src="https://img.shields.io/badge/React-18.3.1-149ECA?style=flat-square&logo=react" />
  <img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-5.6.3-3178C6?style=flat-square&logo=typescript" />
  <img alt="Tailwind CSS" src="https://img.shields.io/badge/Tailwind_CSS-3.4.14-06B6D4?style=flat-square&logo=tailwindcss" />
  <img alt="Supabase" src="https://img.shields.io/badge/Supabase-PostgreSQL_%26_RLS-3ECF8E?style=flat-square&logo=supabase" />
</p>

---

## Overview

**Shashwat Hospital** is a full-stack orthopaedic and surgical healthcare web application featuring:

- A modern public hospital website with interactive biomechanical & clinical tools (Foot & Ankle Pain Zone Checker, 3D Custom Orthotics Analyzer, Joint Recovery Calculator, Surgical Tech Customizer, and 5-step OPD Appointment Wizard).
- Three role-protected clinical portals: **Hospital Admin Console**, **Doctor Clinical Portal**, and **Patient Self-Portal**.
- A Supabase PostgreSQL persistence layer with Row Level Security (RLS), immutable audit logging, PII redaction, and an optional standalone in-memory demo fallback for local development.
- Indian healthcare & data protection compliance pages (DPDP Act 2023 Privacy Policy, Medical Terms & Disclaimers, Patient Rights Charter, Refund Policy, and Grievance Redressal).

---

## Key Features

### Public Clinical Experience
- **Interactive Orthopaedic Tools:**
  - **Foot & Ankle Clinic (`/foot-and-ankle`):** Interactive pain zone explorer and 3D laser custom orthotics & gait analyzer.
  - **Recovery & Surgical Explorers:** Joint recovery timeline calculator and surgical technology customizer.
  - **Guided Scheduling (`/appointment` & `/second-opinion`):** 5-step OPD appointment booking wizard and second-opinion upload workflow (supports PDF/image medical reports up to 10 MB).
- **Comprehensive Medical Content:** Dedicated directories for `/doctors`, `/conditions`, `/treatments`, `/facilities`, `/orthopaedics`, `/rehabilitation`, `/emergency`, `/health-library`, and `/patient-stories`.
- **No-Fabrication Verification Guard (`lib/verify.ts`):** Unverified hospital metadata is marked `VERIFY_WITH_HOSPITAL` in `data/hospital.ts` and `data/doctors.ts` and guarded with `isVerified()` so unconfirmed contact details are never rendered as live links.
- **Multi-Language Support (`lib/i18n/translations.ts`):** Built-in UI translations and language switcher.

### Triple-Surface Clinical Portals & Security
- **Middleware Route Protection (`middleware.ts`):** Protects `/admin/*`, `/doctor/*`, `/patient/*`, and their corresponding `/api/*` endpoints.
- **Admin Dashboard (`/admin`):** Manage OPD appointments, second-opinion requests, triage priorities, doctor roster, and dashboard statistics.
- **Doctor Portal (`/doctor`):** View assigned patients, visit histories, and submit append-only clinical treatment notes.
- **Patient Portal (`/patient`):** Authenticated view for upcoming consultations, visit records, and medical reports.
- **Security & Compliance (`lib/security.ts`, `lib/audit.ts`):** PII scrubbing before logging, audit event tracking, and an API security verification script (`scripts/verify-security.js`).

### Database & Notifications
- **Supabase Schema (`supabase/schema.sql`):** 9 tables, 3 custom ENUMs, and 33 Row Level Security (RLS) policies isolating admin, doctor, and patient data.
- **Notification Integrations (`lib/notifications/`):** Ready-to-wire dispatchers for Email (Resend), WhatsApp Cloud API (Meta Graph API), and Web Push.
- **Standalone Demo Mode:** Supports running locally with an in-memory store when `ALLOW_DEV_FALLBACK` / offline mode is used without external Supabase credentials.

---

## Tech Stack

| Layer | Technology |
| --- | --- |
| **Framework** | Next.js `14.2.15` (App Router) |
| **Frontend** | React `18.3.1`, TypeScript `5.6.3`, Tailwind CSS `3.4.14`, Lucide React, Canvas Confetti |
| **Backend & Auth** | Next.js Route Handlers (`app/api/*`), `@supabase/supabase-js` `2.116.0`, `@supabase/ssr` `0.12.7` |
| **Database** | PostgreSQL via Supabase (`supabase/schema.sql`) |
| **Quality & Testing** | ESLint `8.57.1` (`eslint-config-next`), custom API security suite (`scripts/verify-security.js`) |

---

## Project Structure

```text
shashwat-hospital/
├── app/
│   ├── page.tsx                         # Main landing page
│   ├── layout.tsx & globals.css         # Root layout & dark glassmorphic theme
│   ├── about/ & contact/                # Hospital overview, location & contact
│   ├── appointment/ & second-opinion/   # OPD booking wizard & report upload form
│   ├── conditions/ & treatments/        # Dynamic [slug] clinical guides
│   ├── doctors/ & facilities/           # Specialist directory & hospital facilities
│   ├── foot-and-ankle/ & orthopaedics/  # Sub-specialty hubs
│   ├── emergency/ & rehabilitation/     # Trauma care & post-op rehab pages
│   ├── health-library/ & patient-stories/
│   ├── privacy-policy/, terms/, patient-rights/, refund-policy/, grievance-redressal/
│   ├── admin/, doctor/, patient/        # Role-based portals & login pages
│   └── api/                             # 12 REST Route Handlers (appointments, admin, doctor, patient)
├── components/                          # 39 React components (public UI, admin & doctor layouts)
├── data/                                # 10 typed datasets (hospital, doctors, treatments, conditions, etc.)
├── lib/
│   ├── supabase/                        # client.ts, server.ts, service.ts, auth-helper.ts
│   ├── notifications/                   # email.ts, whatsapp.ts, webpush.ts
│   ├── i18n/translations.ts             # Multi-language dictionary
│   ├── audit.ts, security.ts, verify.ts # Audit logging, PII redaction & verification guards
│   └── site.ts, utils.ts
├── public/                              # Static assets & PWA manifest.json
├── scripts/verify-security.js           # Automated API authorization & sanitization check
├── supabase/schema.sql                  # PostgreSQL DDL (9 tables, 3 ENUMs, 33 RLS policies)
├── types/database.ts                    # Database TypeScript interfaces
├── middleware.ts                        # Route & API auth middleware
├── .env.example                         # Environment variable template
└── campus-connect/                      # Separate archived sub-project (own README & deployment docs)
```

---

## Getting Started

### Prerequisites

- **Node.js** 18.17+ (v20 LTS recommended)
- **npm** 9+
- *(Optional)* A **Supabase** project for persistent PostgreSQL storage and authentication

### 1. Install Dependencies

```bash
npm install
```

### 2. Configure Environment Variables

Copy `.env.example` to `.env.local` and fill in your values:

```bash
cp .env.example .env.local
```

| Variable | Purpose | Required |
| --- | --- | --- |
| `NEXT_PUBLIC_SITE_URL` | Canonical URL for sitemaps, OpenGraph, and redirects | Recommended |
| `NEXT_PUBLIC_SUPABASE_URL` | Supabase project URL | For live DB/Auth |
| `NEXT_PUBLIC_SUPABASE_ANON_KEY` | Supabase public anonymous key | For live DB/Auth |
| `SUPABASE_SERVICE_ROLE_KEY` | Server-only Supabase service role key (never expose client-side) | For admin server routes |
| `ALLOW_DEV_FALLBACK` | Enables in-memory demo store for local offline testing (`false` in production) | Optional |
| `RESEND_API_KEY`, `HOSPITAL_ALERT_EMAIL`, `HOSPITAL_FROM_EMAIL` | Staff & patient transactional email alerts | Optional |
| `WHATSAPP_ACCESS_TOKEN`, `WHATSAPP_PHONE_NUMBER_ID`, `WHATSAPP_TEMPLATE_NAME` | Meta WhatsApp Cloud API notifications | Optional |
| `TEST_BASE_URL` | Target URL for `scripts/verify-security.js` (default: `http://localhost:3000`) | Optional |

### 3. Provision the Database (Supabase)

1. Open the **SQL Editor** in your Supabase dashboard.
2. Execute [`supabase/schema.sql`](./supabase/schema.sql) to create all 9 tables, 3 ENUMs, indexes, triggers, and 33 RLS policies.
3. Add your Supabase URL and keys to `.env.local`.

### 4. Run Locally

```bash
# Development server (http://localhost:3000)
npm run dev

# Production build & start
npm run build
npm run start

# Lint check
npm run lint
```

### 5. Run Security & Authorization Checks

With the server running in another terminal:

```bash
node scripts/verify-security.js
```

---

## Documentation

Additional project documentation included in this repository:

- [`HANDOVER.md`](./HANDOVER.md) — Architecture, environment setup, and database migration guide
- [`RECOVERY_AUDIT.md`](./RECOVERY_AUDIT.md) — Detailed codebase and verification audit
- [`FILE_INVENTORY.md`](./FILE_INVENTORY.md) — File-by-file inventory
- [`DISPOSABLE_SUPABASE_TESTING_GUIDE.md`](./DISPOSABLE_SUPABASE_TESTING_GUIDE.md) — Guide for testing with a disposable Supabase instance
- [`campus-connect/README.md`](./campus-connect/README.md) — Documentation for the separate `campus-connect` directory

---

## Deployment

Deploy seamlessly to **Vercel** (recommended for Next.js App Router + API routes) or any Node.js hosting provider:

1. Push the repository to GitHub.
2. Import the project in **Vercel**.
3. Configure all environment variables from `.env.example` in the Vercel project settings (keep `ALLOW_DEV_FALLBACK=false` in production).
4. Deploy.
