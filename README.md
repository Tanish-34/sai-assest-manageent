# Sai Asset Management — Corporate Advisory Group, Nagpur

Production-ready React + TypeScript + Tailwind CSS corporate website and Supabase-powered Lead Management System built strictly from the official business brochure and resume of **Prashant A. Bahad** / **Sai Asset Management**.

## Features Implemented

- **Public Corporate Website (`/`)**
  - **Home (Hero)**, **About Us** (firm profile + Prashant A. Bahad spotlight), **Our Services** (11 Financial Products with category filters & service-to-form pre-selection), **Experience** (10+ years & 9 credit proposal expertise areas), **Advisory Scope**, **Why Choose Us**, **Request a Service**, and **Contact Us** (WhatsApp, `tel:`, `mailto:`, Google Maps embed & Get Directions).
- **Service Request System (`#request-service`)**
  - Client-side field validation, duplicate-submission lock, unique Request ID (`SAM-YYYYMMDD-XXXXXX`), timestamp capture, confirmation view, and WhatsApp share shortcut.
- **Protected Admin Dashboard (`/admin`)**
  - Protected via Supabase Authentication (`signInWithPassword`), KPI counters, Service-wise Request Analytics, Pipeline Status Breakdown, Search, Filter by Status, Sort (Newest/Oldest), Status Updates (`Pending`, `Contacted`, `In Progress`, `Completed`), and Delete with confirmation.
- **Legal Pages**: `/privacy-policy` and `/terms`.

## Required Environment Variables

Create a `.env` file in the project root (copy `.env.example`):

```env
VITE_SUPABASE_URL=https://your-project-id.supabase.co
VITE_SUPABASE_ANON_KEY=your-supabase-anon-key
```

> **Security Note:** Never place a Supabase `service_role` key in frontend code or `.env` files prefixed with `VITE_`.

## Supabase Database & Security Setup

1. Open your Supabase Dashboard -> **SQL Editor**.
2. Execute `supabase/schema.sql`. This creates:
   - `public.services` (seeded with all 11 financial products)
   - `public.service_requests` (with `Pending` default status and strict status constraints)
   - **Row Level Security (RLS)** policies ensuring anonymous visitors (`anon`) can **only INSERT** new requests (`status = 'Pending'`) and cannot read, update, or delete other customers' inquiries.
3. In Supabase Dashboard -> **Authentication -> Providers -> Email**:
   - Disable public sign-ups so unauthorized visitors cannot register admin accounts.
   - Manually create your administrator account under **Authentication -> Users -> Add User**.

## Local Development & Deployment

```bash
npm install
npm run dev
npm run build
```

SPA routing configurations are included for both **Netlify** (`netlify.toml`) and **Vercel** (`vercel.json`).
