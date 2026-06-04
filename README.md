# AffiliateAI — AI-Powered Affiliate Content SaaS

A production-ready, full-stack SaaS for building AI-powered affiliate content platforms. Ship your own SEO + content marketing tool in days, not months.

[![Next.js](https://img.shields.io/badge/Next.js-15-black)](https://nextjs.org)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.8-blue)](https://typescriptlang.org)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind-v4-06B6D4)](https://tailwindcss.com)
[![License: Commercial](https://img.shields.io/badge/License-Commercial-green.svg)](LICENSE)

## Just bought this? Start here

| | |
|---|---|
| **First time setup** | [QUICKSTART.md](./QUICKSTART.md) — get running in 10 min |
| **Going to production** | [DEPLOYMENT.md](./DEPLOYMENT.md) — Vercel, Docker, AWS |
| **Make it yours** | [CUSTOMIZATION.md](./CUSTOMIZATION.md) — brand, colors, pricing |
| **License terms** | [LICENSE](./LICENSE) |

## What's included

A complete, deployable SaaS — not a UI kit, not a demo:

- **31 working routes** — dashboard, articles, keywords, analytics, billing, admin, marketing
- **Full Stripe billing** — 4 plans, checkout, customer portal, webhook
- **Working AI article generation** — streaming via Vercel AI SDK (OpenAI + Anthropic)
- **Live keyword research** — GPT-4o generates SEO data, intents, related topics
- **WordPress publishing** — REST API integration with credential testing
- **Admin panel** — user management, plan changes, revenue stats
- **6-language UI** — EN, AR (RTL), FR, ES, DE, ZH
- **Marketing pages** — pricing, terms, privacy, help
- **Production build verified** — `pnpm build` ✓ 31 routes

## Features

- **AI Content Generation** — Stream SEO articles with OpenAI/Anthropic/Groq (provider-agnostic)
- **SEO Keyword Research** — AI-powered keyword discovery with volume, difficulty, CPC, intent
- **Keyword Clustering** — Group keywords into topic clusters automatically
- **WordPress Publisher** — Auto-publish articles directly to WordPress via REST API
- **Affiliate Link Manager** — Link cloaking, click tracking, Amazon Associates integration
- **Analytics Dashboard** — Track traffic estimates, clicks, and revenue
- **Multi-language** — EN, AR (RTL), FR, ES, DE, ZH with `next-intl`
- **Authentication** — NextAuth v5 with Google, GitHub, Magic Link
- **Billing** — Stripe subscriptions (Starter/Pro/Agency) + Lemon Squeezy adapter
- **Background Jobs** — Trigger.dev v3 for scheduled content generation
- **Dark Mode** — Full dark mode with `next-themes`
- **Self-Hostable** — Full Docker Compose support

## Tech Stack

| Layer | Technology |
|---|---|
| Framework | Next.js 15 + React 19 (App Router) |
| UI | shadcn/ui + Tailwind CSS v4 |
| Auth | NextAuth v5 (Auth.js) |
| Database | Drizzle ORM + PostgreSQL (Neon) |
| AI | Vercel AI SDK v4 (OpenAI/Anthropic/Groq) |
| State | TanStack Query v5 + Zustand |
| Forms | React Hook Form + Zod |
| Email | Resend + React Email |
| Payments | Stripe + Lemon Squeezy |
| i18n | next-intl (6 languages) |
| Background | Trigger.dev v3 |
| Testing | Vitest + Playwright |
| Monorepo | Turborepo |
| Deployment | Vercel + Docker |

## Quick Start

### Prerequisites
- Node.js >= 20
- pnpm >= 9
- PostgreSQL database (local or [Neon](https://neon.tech) free tier)

### 1. Install
```bash
unzip affiliate-content-saas.zip
cd affiliate-content-saas
pnpm install
```

### 2. Environment
```bash
cp apps/web/.env.example apps/web/.env
# Fill in DATABASE_URL, NEXTAUTH_SECRET, OAuth credentials, and AI keys
```

Minimum required:
- `DATABASE_URL` — PostgreSQL connection (free tier on neon.tech)
- `NEXTAUTH_SECRET` — Generate with `openssl rand -base64 32`
- `OPENAI_API_KEY` or `ANTHROPIC_API_KEY` — For AI generation

Optional:
- `AUTH_GOOGLE_ID` / `AUTH_GOOGLE_SECRET` — Sign in with Google
- `AUTH_GITHUB_ID` / `AUTH_GITHUB_SECRET` — Sign in with GitHub
- `STRIPE_SECRET_KEY` + price IDs — Live billing flow
- `RESEND_API_KEY` — Email magic-link sign-in

See `apps/web/.env.example` for the full annotated list.

### 3. Database
```bash
pnpm db:push      # Create schema
pnpm db:seed      # Populate demo data (3 projects, 12 articles, 30 days analytics)
```

### 4. Run
```bash
pnpm dev
```

Open [http://localhost:3000](http://localhost:3000)

## Docker (Self-Hosted)

```bash
cp .env.example .env
# Fill in credentials
docker-compose up -d
```

Services:
- **web** → http://localhost:3000
- **api** → http://localhost:4000
- **postgres** → localhost:5432
- **redis** → localhost:6379

## Project Structure

```
affiliate-content-saas/
├── apps/
│   ├── web/           # Next.js 15 frontend
│   │   ├── app/
│   │   │   └── [locale]/        # i18n routing
│   │   │       ├── (marketing)/ # Landing page
│   │   │       ├── (dashboard)/ # App dashboard
│   │   │       └── (auth)/      # Login/Register
│   │   ├── components/          # React components
│   │   ├── lib/                 # Auth, DB, Stripe
│   │   └── hooks/               # TanStack Query hooks
│   ├── api/           # Express.js API
│   └── worker/        # Trigger.dev background jobs
├── packages/
│   ├── db/            # Drizzle schema
│   ├── auth/          # NextAuth config
│   ├── ai/            # Vercel AI SDK wrapper
│   └── email/         # React Email templates
├── messages/          # i18n translation files
│   ├── en.json
│   ├── ar.json        # Arabic (RTL)
│   ├── fr.json
│   ├── es.json
│   ├── de.json
│   └── zh.json
└── prisma/            # Database seeds
```

## Multi-language (RTL Support)

The app supports 6 languages with full RTL support for Arabic:

```tsx
// Automatically applied in app/[locale]/layout.tsx
<html lang={locale} dir={isRtl(locale) ? "rtl" : "ltr"}>
```

Language switcher available in the header and dashboard sidebar.

## AI Providers

Configure your preferred AI provider in `.env`:

```bash
AI_PROVIDER=openai      # openai | anthropic | groq
OPENAI_API_KEY=sk-...
```

The Vercel AI SDK abstracts all providers — swap with one env var.

## Customization

See [CUSTOMIZATION.md](./CUSTOMIZATION.md) for:
- Brand renaming and color theme
- Pricing plan configuration
- Adding new languages
- Switching AI providers
- Database schema changes

## License

Commercial license — see [LICENSE](./LICENSE). Includes 6 months of email support and 1 year of free updates.

---

Built with [Next.js](https://nextjs.org) · [shadcn/ui](https://ui.shadcn.com) · [Vercel AI SDK](https://sdk.vercel.ai)
