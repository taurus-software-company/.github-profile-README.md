<div align="center">

<img src="./public/assets/og-image.png" alt="T4URUS SOFTWARE — Solving Your IT Problems. Securing Your Future." width="760" />

# TAURUS SOFTWARE (`T4URUS SOFTWARE`)

**Solving Your IT Problems. Securing Your Future.**

*Premium Software Q&A, IT Troubleshooting, and Custom Development — A Proud Sister Company of [Stratix IT](https://stratixit.netlify.app/).*

![Next.js](https://img.shields.io/badge/Next.js-15.2-000000?style=flat-square&logo=nextdotjs&logoColor=00F0FF)
![React](https://img.shields.io/badge/React-19-0A0A0A?style=flat-square&logo=react&logoColor=00F0FF)
![TypeScript](https://img.shields.io/badge/TypeScript-5.8-0B1B3D?style=flat-square&logo=typescript&logoColor=00F0FF)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-v4-0A0A0A?style=flat-square&logo=tailwindcss&logoColor=00F0FF)
![Supabase](https://img.shields.io/badge/Supabase-PostgreSQL_%26_RLS-0B1B3D?style=flat-square&logo=supabase&logoColor=00F0FF)

</div>

---

## Overview

**TAURUS SOFTWARE** (`T4URUS SOFTWARE`) is the software engineering, technical Q&A, and IT support web platform built to complement [Stratix IT](https://stratixit.netlify.app/)'s infrastructure and hardware services.

This repository contains the Next.js App Router application, Tailwind CSS v4 cyber-minimalist design system, Supabase database schema, brand assets, and standalone Docker configuration for self-hosted deployment.

---

## Tech Stack

| Layer | Technology |
| :--- | :--- |
| **Framework** | Next.js 15 (App Router, Turbopack), React 19, TypeScript 5 |
| **Styling & Icons** | Tailwind CSS v4 (`@tailwindcss/postcss`), Lucide React |
| **Database & Auth** | Supabase (`@supabase/supabase-js`, PostgreSQL + Row Level Security) |
| **Object Storage** | MinIO (S3-compatible bucket `taurus-public-assets`) |
| **Container & CI/CD** | Docker (`node:22-alpine` standalone), Coolify (Self-Hosted PaaS) |
| **Control Panel & Proxy** | HestiaCP (Ubuntu 24.04 LTS, Nginx Reverse Proxy, Let's Encrypt SSL, DNS, Email) |

---

## Core Pages & Routes

- **`/` (Home):** Cyber-minimalist hero with `T4URUS` emblem watermark, Stratix IT trust banner, and core services grid (IT Troubleshooting, Software Q&A, Custom Development).
- **`/services`:** Detailed overview of IT support, software Q&A, and custom development offerings.
- **`/support` (Q&A & Support Portal):** Validated ticket submission form (`SupportForm`) backed by Supabase (`client_inquiries`), Turnstile/honeypot bot protection, and automated team notifications.
- **`/about`:** Company background and the synergy between **Stratix IT** and **T4URUS SOFTWARE**.
- **`/privacy` & `/terms`:** Data handling, privacy policy, and terms of service.

---

## Repository Structure

```text
taurus-software/
├── .agents/
│   ├── assets/
│   │   └── logo.png                      # Approved brand & logo visual blueprint
│   ├── SKILL.md                          # Master project, architecture & sprint plan
│   └── taurus-software-website-sql.sql   # Supabase schema & RLS policies
├── design/
│   ├── exports/                          # Favicons, app icons, logo mark & lockup PNGs
│   └── preview-foundations.png           # Design system preview
├── public/
│   └── assets/                           # Official branding, OG banner, icons & SVGs
├── src/
│   ├── app/
│   │   ├── api/                          # API route handlers
│   │   ├── about/                        # About Us page
│   │   ├── privacy/                      # Privacy Policy page
│   │   ├── services/                     # Services overview page
│   │   ├── support/                      # Q&A & Support Portal page
│   │   ├── terms/                        # Terms of Service page
│   │   ├── globals.css                   # Tailwind CSS v4 theme & global styles
│   │   ├── layout.tsx                    # Root layout, fonts & metadata
│   │   └── page.tsx                      # Home page
│   ├── components/
│   │   ├── Footer.tsx                    # Site footer with Stratix IT cross-link
│   │   ├── Navbar.tsx                    # Responsive navigation header
│   │   └── SupportForm.tsx               # Validated Q&A / ticket submission form
│   └── lib/
│       └── supabase.ts                   # Supabase client configuration
├── .env.example                          # Environment variable template
├── Dockerfile                            # Multi-stage standalone production build
├── next.config.ts                        # Next.js configuration
├── package.json                          # Dependencies & scripts
├── postcss.config.mjs                    # PostCSS / Tailwind v4 config
├── tsconfig.json                         # TypeScript configuration
└── README.md                             # Repository overview & setup guide
```

---

## Local Development

### Prerequisites
- **Node.js** `22.x` (LTS)
- **pnpm** (`corepack enable` or `npm install -g pnpm`)
- A **Supabase** project (Cloud or self-hosted)

### 1. Install Dependencies
```bash
pnpm install
```

### 2. Configure Environment Variables
Copy `.env.example` to `.env.local` and fill in your credentials (never commit `.env.local` to Git):
```bash
cp .env.example .env.local
```

| Variable | Scope | Description |
| :--- | :--- | :--- |
| `NEXT_PUBLIC_SUPABASE_URL` | Public | Your Supabase project URL |
| `NEXT_PUBLIC_SUPABASE_ANON_KEY` | Public | Supabase anonymous/publishable key |
| `SUPABASE_SERVICE_ROLE_KEY` | Server-only | Supabase service role key for privileged server actions/API routes |
| `MINIO_ENDPOINT` | Server-only | MinIO S3-compatible endpoint URL |
| `MINIO_ACCESS_KEY` | Server-only | MinIO access key |
| `MINIO_SECRET_KEY` | Server-only | MinIO secret key |
| `TURNSTILE_SECRET_KEY` | Server-only | Cloudflare Turnstile secret key for `/support` bot protection |

### 3. Initialize the Database
Run [`.agents/taurus-software-website-sql.sql`](./.agents/taurus-software-website-sql.sql) in the Supabase SQL Editor to create the `client_inquiries` table and enable Row Level Security (RLS) policies.

### 4. Run & Verify
```bash
pnpm dev        # Start local dev server with Turbopack (http://localhost:3000)
pnpm typecheck  # Run TypeScript type checking (tsc --noEmit)
pnpm lint       # Run ESLint
pnpm build      # Create production build
```

---

## Self-Hosted Production Deployment

The production environment runs on **Ubuntu 24.04 LTS** with strict port separation to avoid reverse-proxy conflicts:

1. **HestiaCP (`:8083`):** Manages OS-level DNS, email, UFW firewall, Let's Encrypt SSL, and the public Nginx reverse proxy on ports `80` / `443`.
2. **Coolify (`:8000`):** Builds and runs the Next.js container using the root [`Dockerfile`](./Dockerfile) (`output: "standalone"`, exposing port `3000` on `127.0.0.1:3000`) alongside MinIO, with Traefik kept off public `80` / `443`.
3. **Reverse Proxy:** HestiaCP's custom Nginx template proxies `https://` traffic to `http://127.0.0.1:3000` with WebSocket upgrade headers enabled.

To test the production Docker image locally:
```bash
docker build -t taurus-software .
docker run -p 3000:3000 --env-file .env.local taurus-software
```

---

## Documentation

- **Master Project & Infrastructure Plan:** [`.agents/SKILL.md`](./.agents/SKILL.md)
- **Database Schema & RLS:** [`.agents/taurus-software-website-sql.sql`](./.agents/taurus-software-website-sql.sql)
- **Brand Logo Blueprint:** [`.agents/assets/logo.png`](./.agents/assets/logo.png)
