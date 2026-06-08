# LeadFlow AI

AI-Powered Lead Generation & Outreach Platform — built for hackathon demos.

## Features

- **AI Lead Scraping** — Discover and score prospects by industry, location, role
- **AI Lead Qualification** — Hot / Warm / Cold scoring (0–100)
- **AI Email Personalization** — Generate subject lines, pain points, CTAs
- **LinkedIn Prospecting** — Prospect profiles + AI icebreakers
- **Automated Outreach** — Campaign creation, launch, and analytics
- **CRM Sync** — HubSpot, Salesforce, Pipedrive mock integrations
- **Analytics Dashboard** — Funnel, response trends, campaign performance

## Tech Stack

- Next.js 15+ (App Router) · TypeScript · Tailwind CSS
- Shadcn-style UI · Framer Motion · React Query · Recharts
- Prisma ORM · SQLite (local) / PostgreSQL (production)
- JWT Authentication

## Quick Start

```bash
npm install
npm run db:setup
npm run dev
```

Open [http://localhost:3000](http://localhost:3000)

### Demo Login

- **Email:** demo@leadflow.ai
- **Password:** demo1234

## PostgreSQL (Production)

Update `.env`:

```
DATABASE_URL="postgresql://user:password@host:5432/leadflow?schema=public"
```

Change `provider` in `prisma/schema.prisma` from `sqlite` to `postgresql`, then:

```bash
npx prisma db push
npm run db:seed
```

Compatible with Railway, Supabase, and Vercel deployments.

## Scripts

| Command | Description |
|---------|-------------|
| `npm run dev` | Start development server |
| `npm run build` | Production build |
| `npm run db:setup` | Push schema + seed data |
| `npm run db:seed` | Seed database only |

## Seed Data

- 500 leads per demo user
- 1000 emails
- 20 campaigns
- 50 CRM sync records
- LinkedIn prospects, activities, notifications

## Deployment

**Vercel:** Connect repo, set `DATABASE_URL` and `JWT_SECRET` env vars.

**Database:** Use Railway or Supabase PostgreSQL.
