# TRA — Travel Reimbursement Application

B2B SaaS for managing travel requests, approvals, and reimbursements. A modern,
multi-tenant rebuild of an enterprise Power Platform system I architected and ran in
production for a 50,000-student public school district.

## Why it exists

Most reimbursement flows are spreadsheets and approval emails held together by hope.
I built the real thing as an Application Developer there (April 2024 to January 2026):
multi-stage estimate to GL to audit to final approval, role-based visibility, and
compliant document archival. TRA carries that hard-won workflow knowledge onto a
current stack so any organization can run it.

## Features

- Travel request submission with multi-level approval routing
- Reimbursement processing tied to requests
- Role-based access (admin, approver, requester)
- Dashboard, requests, approvals, reimbursements, and settings surfaces
- Enterprise SSO via WorkOS AuthKit

## Stack

- **Next.js 16** (App Router) + **React 19**
- **TypeScript**
- **Prisma** + **PostgreSQL** (`@prisma/adapter-pg`)
- **WorkOS AuthKit** for authentication and SSO
- **Tailwind CSS** + lucide-react

## Getting started

```bash
npm install
cp .env.example .env   # set DATABASE_URL + WorkOS keys
npx prisma migrate dev
npm run dev            # http://localhost:3000
```

### Scripts

| Script | Purpose |
| --- | --- |
| `npm run dev` | Start the dev server |
| `npm run build` | Production build |
| `npm run start` | Serve the production build |
| `npm run lint` | ESLint |

## Status

Active development. Core request and approval flows are in place; billing and
multi-org onboarding are in progress.
