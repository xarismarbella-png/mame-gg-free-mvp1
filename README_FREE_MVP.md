# mame.gg — Free MVP Setup Guide

### 1) Deploy (Vercel)
- Import the `web/` folder as a project.
- Set env: `SECRET_HMAC_KEY` (random long string).
- Deploy → preview URL live.

### 2) Supabase (later)
- Create project, run `db/supabase.sql`.
- Add `NEXT_PUBLIC_SUPABASE_URL` / `NEXT_PUBLIC_SUPABASE_ANON_KEY` to Vercel.

### 3) Solana RPC (later)
- Create a free RPC URL and set `NEXT_PUBLIC_HELIUS_RPC`.

### 4) Local dev
```
cd web
npm i
npm run dev
# http://localhost:3000
```

Endpoints:
- `POST /api/seed` → seed + HMAC
- `POST /api/score` → verifies HMAC (mock accept)
