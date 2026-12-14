# Aqaratkom (عقارك): Real-Estate CRM with WhatsApp Automation

A bilingual (Arabic / English, RTL) CRM for real-estate teams: leads, properties, deals and analytics, plus a WhatsApp Cloud API bot that captures buy, rent and sell requests and turns them into leads.

**Demo:** https://aqaratkom.vercel.app · **Case study:** https://abdullah1amer.github.io/#/case/aqaratkom

> Built in collaboration by **Abdullah Amer** ([@Abdullah1Amer](https://github.com/Abdullah1Amer)) and **[@mohamedsharaf11](https://github.com/mohamedsharaf11)**.

## Architecture

```mermaid
flowchart LR
  WA[WhatsApp users] --> META[Meta Cloud API]
  META -- webhook + HMAC --> API[Express API]
  AG[Agents: React SPA] --> API
  API --> BOT[Bot flow engine]
  API --> DB[(PostgreSQL via Drizzle)]
  BOT --> DB
  API -- send / templates --> META
```

| Layer | Stack |
|---|---|
| Front end | React, TypeScript, Vite, Tailwind CSS, shadcn/ui, TanStack Query, Wouter, Recharts |
| Back end | Node.js, Express, Zod validation |
| Data | PostgreSQL, Drizzle ORM (`shared/schema.ts`) |
| Messaging | WhatsApp Cloud API v18.0 (`server/whatsapp.ts`, `server/whatsapp-bot.ts`) |

## Features
- Leads with source tracking, scoring and pipeline status
- Bilingual property listings and deal stages
- WhatsApp inbox linked to leads, with approved message templates
- Auto-reply bot: purchase, rental, sale and rent-out flows in Arabic (send `0` or `إلغاء` to cancel)
- Dashboard KPIs and analytics; light and dark themes

## Getting started

```bash
cp .env.example .env      # fill in values
npm install
npm run db:push           # create tables
npm run dev               # http://localhost:5000
```

| Variable | Purpose |
|---|---|
| `DATABASE_URL` | PostgreSQL connection string |
| `WHATSAPP_TOKEN` | Cloud API access token |
| `WHATSAPP_PHONE_NUMBER_ID` | Sending phone number ID |
| `WHATSAPP_VERIFY_TOKEN` | Your webhook verification string |
| `WHATSAPP_APP_SECRET` | Meta app secret for signature checks (required in production) |

## API
`/api/leads`, `/api/properties`, `/api/deals`, `/api/conversations`, `/api/templates`, `/api/activities`, `/api/dashboard/stats`, `/api/analytics/*`, plus `GET|POST /webhook` and `/api/whatsapp/*`. See `replit.md` for detail.

## Roadmap
- [ ] Constant-time webhook signature comparison
- [ ] Persist de-duplication IDs in the database
- [ ] Automated tests and CI
- [ ] Role-based permissions in the UI

## Security
See [SECURITY.md](SECURITY.md).
