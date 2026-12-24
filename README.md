# PaaniPulse

Water-issue reporting and urgency-ranked hotspot board for Karachi (CodeStorm Karachi — Paani Alert track).

## Problem
Water shortages, pipe leaks, sewage overflows, and rain flooding reports are scattered across social media and calls, making it unclear which area response teams should visit first.

## Solution
No-login, mobile-first Urdu/English web app that:
1. Captures a photo, GPS or map-tapped location, and optional note, saving both to Supabase.
2. Uses `gemini-3.8-flash` server-side to suggest problem type, severity (1–5), and a short complaint in English and Urdu (editable before submit; manual selection if AI fails or key is missing).
3. Plots saved reports on a free Leaflet + OpenStreetMap map, color-coded by severity.
4. Clusters unresolved reports within 300 m (Haversine distance + BFS connected components) and ranks hotspots using:

   ```
   score = (average severity × 10) + (report count × 5) + min(oldest unresolved hours, 24)
   ```

   Each card displays the exact breakdown and a one-line reason in Urdu and English.
5. Supports one-tap **"I face this too"** confirmations persisted in Supabase.
6. Provides a **Reported → In Progress → Resolved** status board; resolved reports leave active hotspots.

## Tech Stack
- **Next.js 16 (App Router) + TypeScript** — UI and server API routes in one repo
- **Tailwind CSS** — mobile-first water-blue layout, RTL support for Urdu
- **Leaflet + OpenStreetMap** — free maps without a map API key
- **Supabase** — Postgres `reports` table + `report-photos` Storage bucket
- **Google Gemini (`gemini-3.8-flash`)** via `@google/genai` — server-side only (`/api/analyze`)
- **Vercel** — live HTTPS deployment (required for mobile GPS)

## Setup
1. Install dependencies:
   ```bash
   npm install
   ```
2. Run `supabase/schema.sql` in your Supabase SQL Editor (creates `public.reports`, RLS policies, `increment_report_confirmations` RPC, and public `report-photos` bucket).
3. Copy `.env.example` to `.env.local` and fill in:
   - `NEXT_PUBLIC_SUPABASE_URL`
   - `NEXT_PUBLIC_SUPABASE_ANON_KEY` (and optionally `SUPABASE_SERVICE_ROLE_KEY`)
   - `GEMINI_API_KEY`
4. Run locally:
   ```bash
   npm run dev
   ```
5. Build for production:
   ```bash
   npm run build
   ```
6. Deploy to Vercel and add the same environment variables under **Project → Settings → Environment Variables**.

## AI Usage
`POST /api/analyze` sends the uploaded image (if any) and resident note to `gemini-3.8-flash` with JSON output mode (`responseMimeType: "application/json"`). The API key stays on the server only. If `GEMINI_API_KEY` is missing, the API errors, or output validation fails, the route returns a `503`/`502` error and the UI lets the user pick problem type and severity manually. No AI responses are hardcoded.
