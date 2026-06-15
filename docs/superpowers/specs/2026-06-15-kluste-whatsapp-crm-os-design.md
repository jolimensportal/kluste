# Kluste — WhatsApp CRM & Operating System

## Vision
The most powerful WhatsApp CRM and Operating System SaaS on the planet. Multi-tenant, built on Meta's official WhatsApp Cloud API with existing number coexistence, true scalability, and deep AI integration.

## Architecture Overview

```
kluste.com
  └── app.kluste.com (Next.js frontend)
        └── Supabase (Postgres + Edge Functions + Auth + Storage)
              ├── OpenBSP fork → WhatsApp API, AI agents, MCP, billing
              └── wacrm merge → pipelines, deals, broadcasts, flows, automations
```

Both codebases run on Supabase/Next.js. They share one Postgres database, one auth system, one RLS security layer.

## Core Technologies

| Layer | Choice | Rationale |
|-------|--------|-----------|
| Database | Supabase (Postgres) | Shared by both forks, built-in RLS, realtime, auto-scaling |
| Backend | Supabase Edge Functions (Deno) | OpenBSP's architecture, serverless, no infra |
| Frontend | Next.js 16 + React + Tailwind | wacrm's stack, Vercel-deployable |
| WhatsApp API | Meta Cloud API (official) | Embedded Signup for existing number porting |
| AI Runtime | OpenBSP's agent-client + MCP | Multi-provider (OpenAI/Anthropic/Google/Groq) |
| Auth | Supabase Auth | Shared by both, Google/GitHub/email |
| File Storage | Supabase Storage | S3-compatible, RLS-controlled |

## Database Model — Merged Schema

### Shared Tables (from OpenBSP, used by both)

- `organizations` — tenant entity (maps to wacrm's `accounts`)
- `organizations_addresses` — phone numbers per org, WhatsApp WABA config
- `contacts` — customer contacts (shared, both codebases R/W)
- `contacts_addresses` — phone numbers per contact
- `conversations` — messaging conversations (shared)
- `messages` — messages within conversations (shared)
- `agents` — human users + AI agents
- `api_keys` — programmatic access
- `webhooks` — event webhooks
- `quick_replies` — canned responses
- `logs` — system audit log
- `onboarding_tokens` — invitation tokens

### CRM Tables (from wacrm, added alongside)

- `pipelines` — sales pipeline definitions
- `pipeline_stages` — stages within a pipeline
- `deals` — opportunities linked to contacts + conversations
- `broadcasts` — bulk message campaigns
- `broadcast_recipients` — per-contact broadcast tracking
- `message_templates` — Meta-approved template library
- `tags` / `contact_tags` — contact tagging
- `custom_fields` / `contact_custom_values` — custom contact fields
- `contact_notes` — internal notes on contacts
- `profiles` — user profiles within orgs
- `account_invitations` — team invitation system
- `automations` / `automation_steps` / `automation_logs` — no-code automation engine
- `flows` / `flow_nodes` / `flow_runs` / `flow_run_events` — visual chatbot builder
- `message_reactions` — emoji reactions on messages

### Billing Tables (from OpenBSP)

- `products`, `tiers`, `tiers_products` — product catalog
- `plans`, `plans_products` — subscription plans
- `subscriptions`, `usage`, `ledger` — per-org billing
- `invoices`, `invoices_items`, `payments`, `costs` — financial records

## Key Integration Points

| Connection | Type | Purpose |
|------------|------|---------|
| `deals.contact_id` → `contacts.id` | FK | Link deals to contacts |
| `deals.conversation_id` → `conversations.id` | FK | Link deals to WhatsApp conversations |
| `broadcasts.template_name` → `message_templates.name` | Logic | Broadcasts use approved templates |
| `flows` → `conversations` | Logic | Chatbot flows run on conversations |
| `agents (AI)` → all CRM tables | SQL/MCP | AI agents read/write deals, pipelines, contacts |
| `messages` → `whatsapp-dispatcher` | Edge Function | Sends outbound via Meta API |
| `media-preprocessor` → AI agents | Edge Function | Processes inbound media |

## Frontend Layout

```
app.kluste.com
├── /login, /signup
├── /inbox           — Chat inbox (OpenBSP UI)
├── /contacts        — Contact manager (merged)
├── /pipelines       — Sales pipelines (wacrm)
├── /deals           — Deal management (wacrm)
├── /broadcasts      — Broadcast campaigns (wacrm)
├── /flows           — Chatbot builder (wacrm)
├── /automations     — Automation engine (wacrm)
├── /templates       — Message templates (wacrm)
├── /settings        — Org settings, API keys, billing
│   ├── /team        — Team invitations (wacrm)
│   ├── /whatsapp    — WhatsApp number config (OpenBSP Embedded Signup)
│   ├── /ai-agents   — AI agent configuration (OpenBSP)
│   ├── /billing     — Subscription management (OpenBSP)
│   └── /webhooks    — Webhook config (OpenBSP)
└── /dashboard       — Analytics overview
```

## WhatsApp Integration: Embedded Signup Flow

1. Tenant signs up at app.kluste.com
2. Org created → tenant clicks "Connect WhatsApp"
3. Meta Embedded Signup dialog opens (no code redirect)
4. Tenant logs into Meta, selects existing WhatsApp Business Account
5. Meta returns WABA credentials → stored in `organizations_addresses`
6. Existing number is now connected — old chats preserved
7. Webhook configured automatically → messages flow into Kluste

## AI Agent Architecture

- **Agent types:** Human agents (real users) and AI agents (LLM-backed bots)
- **Provider support:** OpenAI, Anthropic, Google, Groq, custom endpoints
- **Protocols:** Chat Completions API, Google A2A, MCP
- **Agent tools:** Built-in MCP client, SQL client, HTTP client, calculator
- **Orchestration:** `agent-client` Edge Function builds context, calls provider, writes response
- **CRM awareness:** AI agents can query deals, pipelines, contacts via SQL tools
- **Per-agent config:** model, temperature, max_tokens, thinking mode, instructions, tools

## Multi-Tenant Security

Every table has Row-Level Security (RLS) enforcing:
- `organization_id IN get_authorized_orgs('member')`
- Roles: owner > admin > member
- JWT auth for browser users, API key auth for programmatic access
- One org cannot see another org's data at the database level

## Phased Build Plan

### Phase 1 — Foundation (weeks 1-3)
- Fork OpenBSP, deploy to Supabase
- Connect test WhatsApp number via Embedded Signup
- Verify send/receive messages, agent assignment
- Deploy Next.js shell to Vercel

### Phase 2 — CRM Merge (weeks 4-6)
- Add wacrm's CRM tables to Supabase
- Import/bridge contacts, conversations, messages
- Build pipelines + deals UI
- Get first end-to-end: WhatsApp message → deal creation

### Phase 3 — Broadcasts + Flows (weeks 7-8)
- Message template library + Meta approval flow
- Broadcast engine + delivery tracking
- Visual chatbot builder (flows)
- No-code automation engine

### Phase 4 — AI Agents Deep Integration (weeks 9-10)
- AI agents with CRM tool access
- Auto-deal-creation from conversations
- Sentiment-based pipeline stage moves
- Smart broadcast targeting

### Phase 5 — Multi-Tenant SaaS Polish (weeks 11-12)
- Billing integration (Stripe)
- Team invitations + roles
- White-label domain support
- Onboarding flow
- Analytics dashboard

## Hosting Strategy (Free → Paid)

| Service | Free Tier | Pro Upgrade | Cost |
|---------|-----------|-------------|------|
| Supabase | 500MB DB, 50K edge fn/mo | 8GB DB, no cap | $25/mo |
| Vercel | 100GB bw, 100h serverless | 1TB bw, 1000h | $20/mo |
| Domain | kluste.com | — | Owned |
| Meta API | Pay-per-conversation | Pay-per-conversation | ~$0-50/mo initially |

Total free to build. ~$45/mo at scale.

## Competitive Advantages

1. **Official API only** — no ban risk (unlike Evolution API / Baileys-based competitors)
2. **Existing number porting** — Embedded Signup, users keep old chats
3. **Native AI runtime** — not bolted on, AI agents are first-class database citizens
4. **Billing built-in** — OpenBSP already has subscription management
5. **Supabase foundation** — scales horizontally, RLS-secured, realtime-enabled
6. **True multi-tenant** — not hacked on, designed from the schema up
7. **One stack** — TypeScript everywhere, Deno Edge Functions + Next.js
