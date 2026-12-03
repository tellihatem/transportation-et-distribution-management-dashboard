<p align="center">
  <img src="assets/showcase/cover.png" alt="Logistics & Distribution Dashboard: one ledger for trips, resales, fleet costs and balances" width="100%">
</p>

<h1 align="center">Logistics &amp; Distribution Dashboard</h1>

<p align="center">
  One ledger for transport trips, material resales, fleet costs and every client, driver and supplier balance.<br>
  An Arabic-first desktop app for a building-materials transport company, with a web version from the same codebase.
</p>

<p align="center">
  <img alt="Electron" src="https://img.shields.io/badge/Electron-47848F?logo=electron&logoColor=white">
  <img alt="React 19" src="https://img.shields.io/badge/React_19-20232A?logo=react&logoColor=61DAFB">
  <img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white">
  <img alt="Vite" src="https://img.shields.io/badge/Vite-646CFF?logo=vite&logoColor=white">
  <img alt="Tailwind CSS" src="https://img.shields.io/badge/Tailwind_CSS_4-06B6D4?logo=tailwindcss&logoColor=white">
  <img alt="Express" src="https://img.shields.io/badge/Express-000000?logo=express&logoColor=white">
  <img alt="SQLite" src="https://img.shields.io/badge/SQLite-003B57?logo=sqlite&logoColor=white">
  <img alt="Supabase" src="https://img.shields.io/badge/Supabase_replica-3ECF8E?logo=supabase&logoColor=white">
  <img alt="RTL Arabic" src="https://img.shields.io/badge/UI-Arabic_RTL-2e5bff">
</p>

---

## Overview

A transport and building-materials business runs on two kinds of work: **hauling a client's goods** for a fee, and **buying materials from a factory and reselling them delivered**. Each trip involves a client who owes money, a driver who is owed a wage, and often a factory that is owed for the goods. Before this app, that lived in separate spreadsheets, and the question "how much are we actually owed, and by whom?" took an afternoon to answer.

This dashboard puts every movement of money in one ledger. Trips and resales are recorded once; client payments, driver payouts and supplier payments are allocated against them; and the overview reconciles it all into a single cash-flow equation:

> **received from clients − paid to drivers − paid to suppliers − paid expenses = cash on hand**

Profit is never typed in. The server derives it from the hire and the wage (`server/trip-math.ts`, `server/resale-math.ts`), so no form can post a number that disagrees with its own lines, and a built-in ledger audit checks that every allocation still adds up.

It ships as a signed Windows installer (Electron, with the Express API running as a local utility process on an SQLite file) and also runs as a plain web app.

## Key features

- **Executive overview**: the cash-flow equation, invoiced profit for the period, receivables, driver and supplier payables, and a comparison chart of the main indicators.
- **Client transport trips**: client, material, origin factory, destination, quantity in its own unit (tonnes, m³, units), the hire, the driver's wage and the derived company profit, with payment status per trip.
- **Material resales**: purchase and selling price per unit, multi-trip deliveries, transport billed per trip, and the net real profit per transaction.
- **Client accounts**: outstanding balance per client, payments allocated oldest-first automatically or by hand, and a printable **itemised statement**.
- **Driver settlements**: earnings per driver, settlements, advances and bonuses, with unearned advances kept out of profit.
- **Supplier accounts**: what each factory is owed from resales and invoices, and payments against it.
- **Fleet expenses**: fuel, spare parts, fines and admin costs per truck plate, paid or pending.
- **Search and period filters** on every view; the default period is the current month.
- **Printed documents** with the company letterhead on every page.
- **Backups**: export and import the whole database from the app; optional continuous replication to Supabase for disaster recovery.
- **Ledger audit**: `GET /api/health/ledger-audit` re-derives every balance and reports any allocation that no longer reconciles.

## Visual showcase

> The screens below use realistic mock data: 45 transport trips, 18 resales, 30 fleet expenses, and the client, driver and supplier payments that settle them, entered through the app's own API. The ledger audit reports them clean. The app's UI is Arabic and right-to-left.

### Walkthrough videos

| Desktop | Mobile |
| :---: | :---: |
| [▶ Desktop walkthrough (33s)](assets/showcase/demo-desktop.mp4) | [▶ Mobile walkthrough (20s)](assets/showcase/demo-mobile.mp4) |
| Overview → trips → resales → client statement → drivers → expenses | Overview → trips → client accounts |

### Screens

| Screen | Desktop (1440×900) | Mobile (390×844) |
| --- | :---: | :---: |
| **Executive overview**<br>لوحة القيادة الموحدة | <img src="assets/showcase/desktop-overview.png" width="480"> | <img src="assets/showcase/mobile-overview.png" width="180"> |
| **Client transport trips**<br>رحلات نقل العملاء | <img src="assets/showcase/desktop-transport-trips.png" width="480"> | <img src="assets/showcase/mobile-transport-trips.png" width="180"> |
| **Material resales**<br>بيع وتوصيل المواد | <img src="assets/showcase/desktop-material-resales.png" width="480"> | <img src="assets/showcase/mobile-material-resales.png" width="180"> |
| **Client accounts**<br>حسابات العملاء | <img src="assets/showcase/desktop-client-accounts.png" width="480"> | <img src="assets/showcase/mobile-client-accounts.png" width="180"> |
| **Client statement**<br>كشف حساب | <img src="assets/showcase/desktop-client-statement.png" width="480"> | <img src="assets/showcase/mobile-client-statement.png" width="180"> |
| **Driver settlements**<br>تسوية حسابات السائقين | <img src="assets/showcase/desktop-driver-accounts.png" width="480"> | <img src="assets/showcase/mobile-driver-accounts.png" width="180"> |
| **Supplier accounts**<br>حسابات الموردين | <img src="assets/showcase/desktop-supplier-accounts.png" width="480"> | <img src="assets/showcase/mobile-supplier-accounts.png" width="180"> |
| **Fleet expenses**<br>مصاريف الأسطول | <img src="assets/showcase/desktop-fleet-expenses.png" width="480"> | <img src="assets/showcase/mobile-fleet-expenses.png" width="180"> |
| **New trip form**<br>تسجيل رحلة عميل | <img src="assets/showcase/desktop-new-trip-form.png" width="480"> | <img src="assets/showcase/mobile-new-trip-form.png" width="180"> |

<details>
<summary><b>Full-page captures (desktop)</b></summary>

| View | Capture |
| --- | --- |
| Executive overview | [desktop-overview-full.png](assets/showcase/desktop-overview-full.png) |
| Client transport trips | [desktop-transport-trips-full.png](assets/showcase/desktop-transport-trips-full.png) |
| Material resales | [desktop-material-resales-full.png](assets/showcase/desktop-material-resales-full.png) |
| Client accounts | [desktop-client-accounts-full.png](assets/showcase/desktop-client-accounts-full.png) |
| Driver settlements | [desktop-driver-accounts-full.png](assets/showcase/desktop-driver-accounts-full.png) |
| Supplier accounts | [desktop-supplier-accounts-full.png](assets/showcase/desktop-supplier-accounts-full.png) |
| Fleet expenses | [desktop-fleet-expenses-full.png](assets/showcase/desktop-fleet-expenses-full.png) |

</details>

## Tech stack

| Layer | Choice |
| --- | --- |
| Desktop shell | Electron (single-instance lock; the API runs as a `utilityProcess`), packaged with electron-builder |
| Frontend | React 19, TypeScript, Vite 6, Tailwind CSS 4, Recharts, lucide-react |
| API | Express 4 with TypeScript (`tsx` in development, compiled to `dist-server/` for the installer) |
| Database | SQLite through `better-sqlite3`, WAL mode, versioned SQL migrations in `server/migrations/` |
| Replica | Optional Supabase sync for disaster recovery (`server/sync/`, schema in `supabase/schema.sql`) |
| Money math | One implementation per rule, shared by server and UI: `server/trip-math.ts`, `server/resale-math.ts`, `server/ledgers.ts` |

## Getting started

Requires **Node.js 22+**.

```bash
git clone https://github.com/tellihatem/transportation-et-distribution-management-dashboard.git
cd transportation-et-distribution-management-dashboard
cp .env.example .env
npm install
```

> [!NOTE]
> On npm 11+ install scripts are blocked by default. If `better-sqlite3` fails to load, run `npm rebuild better-sqlite3`.
> To install without downloading Electron (web only), prefix the install with `ELECTRON_SKIP_BINARY_DOWNLOAD=1`.

### Development (two processes)

```bash
npm run dev:server   # API on http://localhost:3001 (SQLite at DATABASE_PATH)
npm run dev          # UI on http://localhost:3000, proxies /api to :3001
```

### Single server (how the installer runs it)

Build the UI once and let Express serve it next to the API on one port:

```bash
npm run build
PORT=3001 npx tsx server/index.ts   # UI and API on http://localhost:3001
```

The database starts **empty**; there is deliberately no seed. Enter data through the app, or import a backup from the header's import button.

### Windows installer

```bash
npm run package:win
```

Signing and the self-signed certificate are covered in [docs/BUILD_AND_SIGN.md](docs/BUILD_AND_SIGN.md). Linux and macOS targets exist as `npm run package:linux` and `npm run package:mac`.

### Configuration

See [.env.example](.env.example): `PORT`, `DATABASE_PATH`, optional `SUPABASE_URL` / `SUPABASE_SERVICE_ROLE_KEY` for the replica, and `SYNC_INTERVAL_MS`. Authentication is disabled because the app runs on a single trusted machine; the login gate (`AuthGate.tsx`, `server/routes/auth.ts`) is still in the code if that changes.

## Project structure

```
├── electron/            # Main process: window, single-instance lock, local API process
├── server/
│   ├── index.ts         # Express app; serves dist/ in production
│   ├── database.ts      # SQLite, migrations, epoch stamp and quarantine
│   ├── migrations/      # 001_init.sql … 014_perf_indexes.sql
│   ├── routes/          # trips, resales, expenses, client/driver/supplier payments, backup, audit
│   ├── trip-math.ts     # Hire, wage, profit
│   ├── resale-math.ts   # Goods margin, transport, invoice total
│   └── sync/            # Supabase replica
├── src/
│   ├── App.tsx          # Overview, trips, resales, expenses
│   ├── components/      # Client, driver and supplier accounts; entry dialog
│   ├── strings.ts       # Every Arabic UI string
│   └── print.ts         # Letterhead printing
└── assets/showcase/     # Screenshots, videos and cover for this README
```

---

<p align="center">Built by <a href="https://thodz.com">THODZ SOLUTIONS</a> · case study: <a href="https://thodz.com/en/work/logistics-dashboard">thodz.com/en/work/logistics-dashboard</a></p>
