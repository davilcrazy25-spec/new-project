# Graphic Designer Portfolio — Full-Stack

Production-ready portfolio site for a graphic designer. Built with Next.js (App Router), Tailwind CSS, Framer Motion, MongoDB (Prisma), NextAuth.js, and Uploadthing.

## Tech Stack

- **Frontend:** Next.js 15 (App Router), Tailwind CSS, Framer Motion
- **Backend:** Next.js API Routes
- **Database:** MongoDB with Prisma ORM
- **Auth:** NextAuth.js (Credentials Provider for Admin)
- **Storage:** Uploadthing for image uploads

## Design

- Ultra-minimalist, high-end agency style
- Colors: Background `#FAF9F6`, Primary `#B7926C`, Text `#1A1A1A`
- Typography: Serif (Playfair Display) for headings, Sans (DM Sans) for body

## Setup

### 1. Install dependencies

```bash
npm install
```

### 2. Environment variables

Copy `.env.example` to `.env` and fill in:

- **DATABASE_URL** — MongoDB connection string (e.g. from [MongoDB Atlas](https://www.mongodb.com/cloud/atlas))
- **NEXTAUTH_SECRET** — Generate with: `openssl rand -base64 32`
- **NEXTAUTH_URL** — `http://localhost:3000` (or your production URL)
- **UPLOADTHING_TOKEN** — From [Uploadthing Dashboard](https://uploadthing.com/dashboard)

### 3. Database

```bash
npx prisma db push
npm run db:seed
```

This pushes the schema to MongoDB and creates a default admin user:

- **Email:** `admin@example.com`
- **Password:** `admin123`

Change these in production (set `ADMIN_EMAIL` and `ADMIN_PASSWORD` when running seed, or create a user manually).

### 4. Run the app

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000). Admin: [http://localhost:3000/admin](http://localhost:3000/admin).

## Uploadthing

To enable image uploads in the admin panel:

1. Sign up at [uploadthing.com](https://uploadthing.com).
2. Create an app and copy **App ID** and **Secret**.
3. Add to `.env`: `UPLOADTHING_TOKEN=your_token`

If you need help: ask “Help me set up the Uploadthing API key” and follow the prompts.

## Features

- **Public:** Navbar with smooth scroll, hero with magnetic CTA, filterable portfolio grid (Branding / Illustration / UI/UX), contact form (React Hook Form + Zod).
- **Admin:** Login, dashboard (project & message counts), add/edit/delete projects with image upload, view messages.

## Scripts

- `npm run dev` — Development server
- `npm run build` — Production build
- `npm run start` — Start production server
- `npm run db:push` — Push Prisma schema to MongoDB
- `npm run db:seed` — Create default admin user
