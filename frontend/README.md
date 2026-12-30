# Nerotix SSO – Financial Admin Dashboard (React SPA)

Thank you for purchasing Nerotix SSO! This is a **fully functional React 19 Single-Page Application** with a complete mock service layer, localStorage-persisted auth, real-time CRUD operations, and rich interactive features — not merely a UI template.

[![Live Demo](https://img.shields.io/badge/Live%20Demo-View%20Online-indigo)](https://nerotix-sso.web.app/)

---

## Key Dynamic Features

| Feature | Details |
|---|---|
| **Authentication** | Login/Signup with form validation, password-strength meter, "Remember Me" via `localStorage` |
| **Persistent Session** | Auth state is persisted across page refreshes using `localStorage` |
| **Full CRUD API Layer** | `src/app/data/api.ts` — 15+ async service modules (invoices, clients, banking, tax, etc.) |
| **Live Data Mutations** | Create, edit, and delete invoices, clients, products, vendors, workflows, team members — all reflected in real time |
| **Search & Filter** | Server-like filtering, sorting, and pagination on all data tables |
| **Drag-and-Drop Kanban** | `react-dnd` powered workflow board with live state |
| **Real-time Notifications** | Toast notifications via `sonner` on all mutations |
| **Collaboration Hub** | Multi-user presence simulation with animated cursors |
| **PWA Support** | Service worker, offline mode, and install prompt |
| **Financial Calculators** | FIRE, Home Affordability, Inflation — stateful calculation engines |
| **System Testing Hub** | Interactive test scenarios with live log output |
| **Theme & Settings** | Dark/Light mode toggle, persisted user preferences |
| **Lazy Code-Splitting** | All pages loaded on-demand with `React.lazy` + `Suspense` |

---

## Getting Started

1. **Unzip** the downloaded package
2. Open the `Source/` folder in your terminal
3. Run `npm install` to install dependencies
4. Run `npm run dev` to start the development server
5. Log in with the pre-filled demo credentials (`user@example.com` / ``)

For full documentation, see `Docs/documentation.html`.

---

## Architecture Overview

```
src/
├── app/
│   ├── data/
│   │   ├── api.ts          ← Async service layer (15+ CRUD modules)
│   │   ├── mock-data.ts    ← Seed data (replace with real API calls)
│   │   └── types.ts        ← Full TypeScript type definitions
│   ├── components/
│   │   ├── auth/           ← Login / Signup pages
│   │   ├── dashboard/      ← KPI cards + live charts
│   │   ├── finance/        ← Invoicing, Banking, Tax, Payments, Subscriptions
│   │   ├── operations/     ← Inventory, Procurement, Vendors
│   │   ├── people/         ← Clients, Team Management
│   │   ├── workspace/      ← Documents, Workflows, Collaboration Hub
│   │   ├── reports/        ← Cash Flow, P&L, Liquidity Risk charts
│   │   └── admin/          ← Settings, PWA, Help, System Testing
│   └── App.tsx             ← Router + localStorage auth persistence
└── lib/                    ← Hooks and utilities
```

---

## Backend Integration

The service layer in `src/app/data/api.ts` is **drop-in ready** for real backends. Each function is `async` and returns a typed `ApiResponse<T>`. To switch from mock to real data:

1. Replace `simulateDelay()` + local state writes with `fetch()` / `axios` calls
2. Point `BASE_URL` to your API server
3. Add auth headers via a request interceptor

No component code changes needed — the signatures stay identical.
