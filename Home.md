# Welcome to the CivilierERP wiki!

CivilierERP is a full-stack ERP platform for the construction and real estate sector, built by **Rajwada Infotech**. It covers finance, material management, engineering, CRM and the day-to-day operations around them, with web and mobile clients on one backend.

## Where to start

| I want to... | Go to |
|---|---|
| Set up a local environment | [[Getting Started]] |
| Understand how the system fits together | [[Architecture]] |
| Ship a release | [[Deployment]] and [[Release Checklist]] |
| Write or run a database migration | [[Database Migrations]] |
| Build the mobile apps | [[Mobile Apps]] |

> Links above show as "create page" until each page exists. Add them one at a time.

## Modules

| Area | What it covers |
|---|---|
| **Finance** | Payments, received payments, journal vouchers, fund transfers, BRS, trial balance, balance sheet, P&L |
| **Material** | Material requests, purchase orders, GRN, stock ledger, stock transfers, vehicle in/out |
| **Engineering / Civil Work DPR** | BOQ, work orders, work done, dependency tracking, activity reporting |
| **CRM** | Applications, bookings, payments and milestones, agreements, sales deed, handover |
| **Sales Automation** | Leads, campaigns, site visits, channel partners, commissions |
| **Fixed Asset** | Register, tagging, assignment, transfer, maintenance, depreciation |
| **Loan** | Loan sanction, EMI schedule, repayments |
| **Maintenance** | Maintenance bills, electricity, security attendance |
| **Follow-up and Tasks** | Task boards, reminders, performance reports |
| **Admin** | Roles, page rights, approval workflows, financial years, masters |
| **Portals** | Supplier portal and customer portal |

## Tech stack

| Layer | Technology |
|---|---|
| Frontend | React, TypeScript, Vite, Tailwind CSS |
| Backend | Node.js, Express |
| Database | SQL Server |
| Cache | Redis |
| Mobile | Expo / React Native, built with EAS |
| Infrastructure | Docker Compose (backend, SQL Server, Redis, Nginx) on AWS EC2 |

## Repository layout

```
CivilierERP/
├── src/                      React web app
├── backend/
│   ├── routes/               API routes
│   ├── services/             business logic and GL posting
│   ├── migrations/           numbered SQL migrations
│   └── scripts/              one-off maintenance scripts
├── mobile-admin/             Admin app
├── mobile-finance-material/  Finance and Material app
├── mobile-Fixed-Asset/       Fixed Asset app
├── mobile-maintenance/       Maintenance app
├── mobile-supplier/          Supplier app
├── scripts/                  deploy and setup scripts
├── docker-compose.yml
└── nginx.conf
```

## Other docs in the repo

- `README.md` for the project overview
- `DEPLOYMENT.md` for deployment notes
- `SECURITY.md` for security policy

## Contributing to this wiki

Keep pages short and task-focused. Put the *why* next to the *how*, and update the page when the process changes. Never paste credentials, `.env` values or server addresses here.