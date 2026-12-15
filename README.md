# Rakshak 🛡️

**Hardware inventory management for police departments.** Track, request, repair and budget for police hardware (PCs, walkie-talkies, webcams and more) from one platform, with a separate dashboard for each level of the chain.

> 🏆 **Smart India Hackathon 2024 — Grand Finalist**

---

## The problem

Police hardware moves between a central store, the department and dozens of stations. It is usually tracked on paper or in scattered spreadsheets. That makes it hard to know what each station has, what is broken, and how much budget next year really needs.

## What Rakshak does

Rakshak gives every level of the chain its own role-based dashboard:

| Role | Route | What they can do |
|---|---|---|
| **Department** | `/department` | Create login IDs for stations and stores · view budget predictions · manage the department's own inventory · view the GP Store's records · allocate budget |
| **Police Station** | `/station` | See its resource records · raise repair & replacement requests · request new resources · view records of items moved between stations |
| **GP Store** | `/gps` | Add items and print barcodes · budget prediction · station-wise records · item distribution · repair & replacement · own inventory · purchase list |

Other features:
- **Sign-in with Firebase Authentication**, with an auth guard on the dashboards
- **Installable PWA**, so stations can use it like an app
- **Barcode printing** for new stock entering the GP Store

## Tech stack

| Layer | Technology |
|---|---|
| Framework | Next.js 14 (App Router), React 18, TypeScript |
| UI | Tailwind CSS, DaisyUI, shadcn/ui (Radix UI), Ant Design, Framer Motion |
| Auth | Firebase Authentication |
| Forms & validation | React Hook Form, Zod |
| Other | next-pwa, UploadThing, web-push |

## Project structure

```
app/
├── (dashboard)/
│   ├── department/   # Department dashboard
│   ├── station/      # Police station dashboard
│   └── gps/          # GP Store dashboard
├── login/
└── page.tsx          # Landing page
components/
├── landing/          # Landing page sections
├── dashboard/        # Sidebar
└── section/          # One folder per dashboard module
config/data/          # Sidebar menus and sample inventory data
lib/                  # Firebase config, auth hook and helpers
UI Design/            # Design PDFs for each dashboard
```

## Getting started

**Prerequisites:** Node.js 18+ and a Firebase project with Email/Password sign-in enabled.

```bash
git clone https://github.com/NiharikaKP/rakshak.git
cd rakshak
npm install
```

Create `.env.local` in the project root:

```env
NEXT_PUBLIC_FIREBASE_API_KEY=
NEXT_PUBLIC_FIREBASE_AUTH_DOMAIN=
NEXT_PUBLIC_FIREBASE_PROJECT_ID=
NEXT_PUBLIC_FIREBASE_STORAGE_BUCKET=
NEXT_PUBLIC_FIREBASE_MESSAGING_SENDER_ID=
NEXT_PUBLIC_FIREBASE_APP_ID=
```

Then run:

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

## Current status

This repository holds the **frontend built during SIH 2024**. The dashboards, navigation and sign-in work. Several modules still use sample data or browser storage, and the budget-prediction screen is a placeholder.

## Future scope

- Connect the dashboards to a real backend and database
- **Budget prediction model** trained on past inventory and repair logs
- **Tamper-proof audit trail** for every hardware transaction (blockchain logging was part of the SIH design)
- **Automatic maintenance scheduling** based on each item's lifecycle
- Caching for frequently used data so dashboards load faster

## Team

Built by a team at **JECRC University** for Smart India Hackathon 2024. I worked on the system logs that feed the inventory and budget-prediction data.
