# Caribupay MVP — Render Ready

This is a deployment-ready MVP for Caribupay.

## What it includes
- Node.js + Express backend
- PostgreSQL database support
- Prisma ORM
- JWT authentication
- Wallet demo
- Demo transaction system
- Waitlist capture
- Simple frontend served from `/public`

## Render settings

Build Command:
```bash
npm install && npx prisma migrate deploy
```

Start Command:
```bash
npm start
```

Environment variables:
```env
DATABASE_URL=your_postgres_database_url
JWT_SECRET=your_long_secret_key
NODE_ENV=production
```

## Local setup

```bash
npm install
npx prisma migrate dev --name init
npm start
```

Then open:

```text
http://localhost:3001
```

## Important
This is a demo MVP. It does not move real money.
Before real fintech launch, you need licensing, KYC, AML, fraud monitoring, payment providers, and legal/compliance support.