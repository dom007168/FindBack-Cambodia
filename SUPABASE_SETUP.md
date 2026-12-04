# Supabase Setup Guide — FindBack Cambodia

## 1. Create Your Supabase Project
1. Sign in at [supabase.com](https://supabase.com) and create a new PostgreSQL project (choose **Singapore `ap-southeast-1`** for lowest latency in Cambodia).
2. Wait for the database to finish provisioning.

## 2. Run SQL Migrations in Order
Open **SQL Editor** in your Supabase Dashboard and execute these 3 migration files sequentially:
1. `supabase/migrations/001_initial_schema.sql` — Extensions (`pgcrypto`, `pg_trgm`), enums, 12 normalized tables, private details guard table, and indexes.
2. `supabase/migrations/002_rls_and_functions.sql` — Row Level Security (RLS) policies, profile auto-provisioning trigger, rate-limiting triggers, `get_platform_stats()`, `compute_item_matches()`, and `public_profiles` view.
3. `supabase/migrations/003_storage_and_seed.sql` — Storage buckets (`item-images`, `claim-proofs`, `chat-attachments`, `avatars`), bucket RLS policies, Realtime publication (`messages`, `notifications`, `claims`), and the 11 official Khmer/English categories.

## 3. Configure Authentication
1. Go to **Authentication -> Providers -> Email** and enable Email/Password sign-in.
2. Set your **Site URL** (e.g. `http://localhost:5173` for local dev, or your production URL) under **Authentication -> URL Configuration**.

## 4. Connect the Frontend
Copy `.env.example` to `.env`:
```bash
cp .env.example .env
```
Fill in your public project credentials from **Project Settings -> API**:
```env
VITE_SUPABASE_URL=https://YOUR_PROJECT_REF.supabase.co
VITE_SUPABASE_ANON_KEY=YOUR_PUBLIC_ANON_KEY
VITE_APP_URL=http://localhost:5173
```
> **Security Rule:** NEVER place the `service_role` key in `.env` or any frontend file.

## 5. Promote Your First Super Admin
After registering your account in the app, run this once in the Supabase SQL Editor:
```sql
update public.profiles
set role = 'super_admin', is_verified = true
where id = (select id from auth.users where email = 'your-admin@example.com');
```
