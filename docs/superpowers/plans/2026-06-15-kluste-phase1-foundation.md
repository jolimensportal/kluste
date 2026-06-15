# Phase 1: Foundation — Fork OpenBSP & Deploy

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Fork OpenBSP, deploy to Supabase + Vercel, connect a test WhatsApp number, verify send/receive.

**Architecture:** OpenBSP is a Supabase-native project — Edge Functions handle WhatsApp webhooks/dispatch, Postgres stores everything, the React UI connects via Supabase client. We fork both the API and UI repos, configure for kluste.com.

**Tech Stack:** Deno Edge Functions, Supabase (Postgres + Auth + Storage), React + Tailwind (UI), Meta Cloud API, Vercel

---

## File Map

```
github.com/kluste/open-bsp-api/     ← Fork of matiasbattocchia/open-bsp-api
  ├── supabase/
  │   ├── migrations/               ← Database schema (already complete)
  │   └── functions/                ← Edge Functions (already complete)
  ├── .github/workflows/release.yml ← GitHub Actions deploy
  └── CLAUDE.md                     ← AI agent guide

github.com/kluste/open-bsp-ui/      ← Fork of matiasbattocchia/open-bsp-ui
  └── (React frontend, deployed to Vercel)
```

No code changes in Phase 1 — pure deployment and configuration.

---

### Task 1: Fork OpenBSP API + UI

**Files:** N/A (GitHub operations)

- [ ] **Step 1: Fork open-bsp-api**

  Go to https://github.com/matiasbattocchia/open-bsp-api and click Fork.
  Set owner to your GitHub org/user, repository name to `open-bsp-api`.
  Do NOT copy only the main branch — copy all branches.

- [ ] **Step 2: Fork open-bsp-ui**

  Go to https://github.com/matiasbattocchia/open-bsp-ui and click Fork.
  Set owner to same org, repository name to `open-bsp-ui`.
  Copy all branches.

- [ ] **Step 3: Clone both locally**

  ```bash
  cd ~/kluste
  git clone git@github.com:kluste/open-bsp-api.git
  git clone git@github.com:kluste/open-bsp-ui.git
  ```

---

### Task 2: Create Supabase Project

**Files:** N/A (Supabase dashboard operations)

- [ ] **Step 1: Create Supabase account**

  Go to https://supabase.com and sign up (or log in).

- [ ] **Step 2: Create new project**

  Click "New project".
  - Name: `kluste`
  - Database Password: Generate a strong password, save it in a password manager
  - Region: Choose closest to your target market (e.g., US East for North America, EU-West for Europe)
  - Pricing Plan: Free
  Click "Create new project". Wait ~2 minutes for provisioning.

- [ ] **Step 3: Note project credentials**

  From Project Settings → API:
  - Project URL (e.g., `https://abc123.supabase.co`)
  - Project ID (e.g., `abc123`)
  - anon public key
  - service_role key (keep secret!)

---

### Task 3: Connect Supabase to open-bsp-api Fork via GitHub Integration

**Files:** N/A (Supabase + GitHub dashboard)

- [ ] **Step 1: Enable GitHub Integration**

  In Supabase dashboard → Project → Settings → Integration → GitHub.
  Click "Authorize GitHub" and follow the OAuth flow.

- [ ] **Step 2: Configure connection**

  - Repository: `kluste/open-bsp-api`
  - Working directory: `.` (the `supabase/` folder is at repo root)
  - Production branch: `main`
  - Click "Enable Integration"

- [ ] **Step 3: Set Vault secrets**

  In Supabase → Project → Settings → Vault → Secrets:
  - Name: `edge_functions_url`
  - Value: `https://<PROJECT_ID>.supabase.co/functions/v1`
  - Name: `edge_functions_token`
  - Value: `<SUPABASE_SERVICE_ROLE_KEY>`

---

### Task 4: Configure Meta App + WhatsApp API Credentials

**Files:** N/A (Meta Developer dashboard)

- [ ] **Step 1: Create Meta Business account**

  If you don't have one, go to https://business.facebook.com and create a Business Portfolio.

- [ ] **Step 2: Create Meta App**

  Go to https://developers.facebook.com/apps → Create App.
  - Use case: Other
  - App type: Business
  - Name: Kluste
  - Add the WhatsApp product.

- [ ] **Step 3: Create System User**

  In Meta Business Suite → Settings → Users → System Users → Add.
  - Name: `kluste-system`
  - Role: Admin
  - Assign the Kluste app with full control.
  - Generate token with permissions: `business_management`, `whatsapp_business_messaging`, `whatsapp_business_management`
  - Copy the token.

- [ ] **Step 4: Note app credentials**

  In Meta App Dashboard → Settings → Basic:
  - App ID
  - App Secret
  Copy both.

- [ ] **Step 5: Set Edge Function secrets in Supabase**

  In Supabase → Edge Functions → Secrets, add:
  - `META_SYSTEM_USER_ID` = system user ID from step 3
  - `META_SYSTEM_USER_ACCESS_TOKEN` = token from step 3
  - `META_APP_ID` = from step 4
  - `META_APP_SECRET` = from step 4
  - `WHATSAPP_VERIFY_TOKEN` = choose a random secure string (e.g., `kluste_verify_2026`)

---

### Task 5: Trigger First Deploy

**Files:**
- Create: `.trigger_deploy` in repo root

- [ ] **Step 1: Create trigger file to force first deploy**

  GitHub → kluste/open-bsp-api → Add file → Create new file
  - Name: `.trigger_deploy`
  - Content: `phase1-init`
  - Commit directly to `main`

- [ ] **Step 2: Verify deploy**

  In Supabase → Edge Functions, check that all functions appear:
  - `whatsapp-webhook`
  - `whatsapp-dispatcher`
  - `whatsapp-manager`
  - `agent-client`
  - `media-preprocessor`
  - `mcp`

  Expected: All functions listed with status "Active".

- [ ] **Step 3: Verify database migrations**

  In Supabase → Database → Tables, confirm the following tables exist:
  - `organizations`
  - `organizations_addresses`
  - `contacts`
  - `contacts_addresses`
  - `conversations`
  - `messages`
  - `agents`
  - `api_keys`
  - `webhooks`
  - `billing.*` tables

---

### Task 6: Configure WhatsApp Webhook

**Files:** N/A (Meta Developer dashboard)

- [ ] **Step 1: Set webhook callback URL**

  In Meta App Dashboard → WhatsApp → Configuration:
  - Callback URL: `https://<PROJECT_ID>.supabase.co/functions/v1/whatsapp-webhook`
  - Verify token: the same string as `WHATSAPP_VERIFY_TOKEN` from Task 4
  - Click "Verify and save"

  Expected: Meta shows "Verified" with green checkmark.

- [ ] **Step 2: Subscribe to webhook fields**

  In the same page, subscribe to:
  - `messages`
  - `account_update`
  - `history`
  - `smb_app_state_sync`
  - `smb_message_echoes`

---

### Task 7: Connect WhatsApp Number

**Files:** N/A (SQL queries in Supabase SQL Editor)

- [ ] **Step 1: Register for a test number**

  In Meta App Dashboard → WhatsApp → API Setup → Generate access token.
  Note the Phone Number ID and WABA ID.
  Send a test message to your personal phone to activate the number.

- [ ] **Step 2: Create an organization**

  Run in Supabase SQL Editor:
  ```sql
  insert into public.organizations (name, extra)
  values ('Default', '{"response_delay_seconds": 0}')
  returning id;
  ```
  Copy the returned organization ID.

- [ ] **Step 3: Register the phone number**

  ```sql
  insert into public.organizations_addresses (
    organization_id,
    service,
    address,
    status,
    extra
  ) values (
    '<org-id-from-step-2>',
    'whatsapp',
    '<PHONE_NUMBER_ID>',
    'connected',
    jsonb_build_object(
      'waba_id',       '<WABA_ID>',
      'phone_number',  '<PHONE_NUMBER_E164>',
      'verified_name', 'Kluste',
      'flow_type',     'new_phone_number',
      'access_token',  '<SYSTEM_USER_TOKEN>'
    )
  );
  ```

---

### Task 8: Deploy UI to Vercel

**Files:** N/A (Vercel dashboard)

- [ ] **Step 1: Create Vercel account**

  Go to https://vercel.com and sign up with GitHub.

- [ ] **Step 2: Import open-bsp-ui**

  Click "Add New" → "Project" → Import `kluste/open-bsp-ui`.
  Framework: Vite (auto-detected).

- [ ] **Step 3: Set environment variables**

  In Vercel project settings → Environment Variables:
  - `VITE_SUPABASE_URL` = Supabase project URL
  - `VITE_SUPABASE_ANON_KEY` = Supabase anon public key

- [ ] **Step 4: Add custom domain**

  In Vercel → Project → Domains:
  - Add `app.kluste.com`
  - Follow DNS instructions to add a CNAME record at your DNS provider pointing to `cname.vercel-dns.com`.
  - Wait for propagation (5-30 min).

- [ ] **Step 5: Deploy**

  Vercel auto-deploys on push to `main`. Trigger a deploy by pushing an empty commit:
  ```bash
  cd ~/kluste/open-bsp-ui
  git commit --allow-empty -m "chore: trigger first deploy"
  git push
  ```
  Verify at `https://app.kluste.com` loads the login page.

---

### Task 9: End-to-End Verification

**Files:** N/A (live testing)

- [ ] **Step 1: Create a user account**

  Go to `app.kluste.com` → Sign up with Google or GitHub.

- [ ] **Step 2: Verify messaging**

  From your personal WhatsApp, send a message to the test number.
  Expected: Message appears in the Kluste inbox within seconds.

- [ ] **Step 3: Send a reply**

  From Kluste inbox, type a reply and send.
  Expected: Reply is received on your personal WhatsApp.

---

### Task 10: Initialize Git Repo for Kluste Project

- [ ] **Step 1: Initialize the kluste project repo**

  ```bash
  cd ~/kluste
  git init
  git add .
  git commit -m "chore: init kluste project with design spec"
  ```

- [ ] **Step 2: Create GitHub repo and push**

  Create a new repo called `kluste` on GitHub (empty, no README).
  ```bash
  git remote add origin git@github.com:kluste/kluste.git
  git push -u origin main
  ```

  This repo contains the design doc, plans, and will later hold the merged CRM codebase.

---

## Verification Checklist

- [ ] `app.kluste.com` loads and shows login page
- [ ] Can sign up with Google/GitHub
- [ ] WhatsApp test number shows as "Connected" in settings
- [ ] Send message from personal phone → appears in Kluste inbox
- [ ] Reply from Kluste → received on personal phone
- [ ] Supabase Edge Functions show no errors in logs
- [ ] Database tables all exist with correct schema
