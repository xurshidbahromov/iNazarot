<div align="center">

# iNazarot

**AI-Powered Enterprise Resource Planning (ERP) Platform**

[![Live Demo](https://img.shields.io/badge/-Live%20Demo-F3F4F6?style=for-the-badge&logo=vercel&logoColor=0B0F14&labelColor=3DD68C)](https://i-nazarot.vercel.app)
[![React 19](https://img.shields.io/badge/-React%2019-11161E?style=for-the-badge&logo=react&logoColor=C9D1D9&labelColor=21262D)](#tech-stack)
[![TypeScript](https://img.shields.io/badge/-TypeScript-11161E?style=for-the-badge&logo=typescript&logoColor=C9D1D9&labelColor=21262D)](#tech-stack)
[![Vite](https://img.shields.io/badge/-Vite-11161E?style=for-the-badge&logo=vite&logoColor=C9D1D9&labelColor=21262D)](#tech-stack)

</div>

---

## Overview

**iNazarot** is a modular, modern web ERP platform designed to unify core business operations — from Point of Sale, CRM, and Warehouse logistics to Finance, HR, Production, and AI-assisted operational insights — inside a fast, responsive interface.

- **Live Deployment:** [i-nazarot.vercel.app](https://i-nazarot.vercel.app)
- **Built for speed:** Powered by React 19, Vite, Zustand, and TanStack React Query with instant keyboard command navigation (`cmdk`).

---

## Core Modules

| Module | Path | Capabilities |
| :--- | :--- | :--- |
| **Dashboard** | `src/pages/Dashboard.tsx` | Executive KPIs, live operational overview, and Recharts visualizations |
| **AI Assistant** | `src/pages/ai/` | AI-assisted business analysis, insights, and workflow automation |
| **CRM** | `src/pages/crm/` | Customer directory, pipelines, interactions, and sales tracking |
| **POS** | `src/pages/pos/` | Fast Point-of-Sale checkout terminal and order management |
| **Finance** | `src/pages/finance/` | Cash flow, transactions, accounts, and financial controls |
| **Warehouse & Supply** | `src/pages/warehouse/`, `src/pages/supply/` | Stock levels, inventory movements, suppliers, and procurement |
| **Distribution** | `src/pages/distribution/` | Logistics, delivery routing, and order fulfillment |
| **Production** | `src/pages/production/` | Manufacturing workflows, resource planning, and batch tracking |
| **HR** | `src/pages/hr/` | Employee records, roles, and organizational management |
| **Reports** | `src/pages/reports/` | Analytical reports with Excel (`.xlsx`) export support |
| **Auth & Settings** | `src/pages/auth/`, `src/pages/settings/` | Authentication flows, system preferences, and help center |

---

## Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Core** | React 19, TypeScript, Vite, React Router v7 |
| **State & Data** | Zustand, TanStack React Query v5 |
| **UI & Motion** | Tailwind CSS, Framer Motion, Lucide Icons, `cmdk`, Sonner |
| **Analytics & Export** | Recharts, SheetJS (`xlsx`), `date-fns` |
| **Deployment** | Vercel |

---

## Project Structure

```text
src/
├── App.tsx            # Root router and application shell
├── layouts/           # Shared dashboard navigation & shell layouts
├── components/        # Reusable UI primitives and domain widgets
├── pages/             # Feature modules (ai, crm, pos, finance, warehouse, hr, production, reports...)
├── store/             # Zustand state stores
├── data/              # Structured schemas and mock/seed datasets
└── utils/             # Formatting, export, and helper utilities
```

---

## Getting Started

### Prerequisites

- Node.js `>= 18`
- npm `>= 9`

### Local Development

```bash
# 1. Clone the repository
git clone https://github.com/xurshidbahromov/iNazarot.git
cd iNazarot

# 2. Install dependencies
npm install

# 3. Start the development server
npm run dev
```

### Production Build & Lint

```bash
npm run build
npm run preview
npm run lint
```

---

## Author

**Xurshid Bahromov** — Full-Stack Software & AI/ML Engineer  
[GitHub](https://github.com/xurshidbahromov) · [LinkedIn](https://linkedin.com/in/xurshid-bahromov) · [Portfolio](https://xurshidbahromov.github.io)
