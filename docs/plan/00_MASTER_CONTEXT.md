# GIFTOLOGY 2.0 — MASTER EXECUTION CONTEXT

PIN IN EVERY AI SESSION • REPOSITORY: [github.com/Raj-baniya/giftology](https://github.com/Raj-baniya/giftology)

| Parameter | Specification |
| --- | --- |
| **Brand Identity** | Giftology — Make Every Moment Gift-Worthy |
| **Active Target** | Commercial, editorial, mobile-first Indian D2C gifting platform |
| **Execution Protocol** | Strict linear progression (Phase 01 -> 06). Complete DoD verification & explicit sign-off required prior to stage transition. |

## Core Mandate

Transform Giftology from a standard catalog structure into an editorial, high-velocity D2C gifting platform anchored on the Supabase PostgreSQL infrastructure.

- **Database Continuity & Safe Evolution:** Non-destructive lifecycle management. Preserve all existing entities (`profiles`, `categories`, `subcategories`, `products`, `product_variants`, `reviews`, `orders`, `order_items`, `settings`, and Play-related tables), foreign keys, and records. Schema modifications must execute strictly via additive, version-controlled SQL migrations.
- **Storefront, UX & Operations Reinvention:** Avoid skinning legacy templates or layouts. Implement a mobile-first, gift-oriented design system across all touchpoints (Homepage, PDP, Cart/Checkout, Operations).

## Technology Foundation

Retain stack components unless an infrastructure audit exposes an architectural blocker.

- **Frontend:** React, TypeScript, Vite, Tailwind CSS, React Router, TanStack Query (server-state synchronization), Zustand (ephemeral builder & UI draft state only).
- **Backend & Persistence:** Supabase (PostgreSQL, Authentication, Realtime engine, Storage buckets, Edge Functions, pg_cron).
- **Payment Rails:** Razorpay (server-orchestrated order lifecycle, cryptographic HMAC signature verification, and decoupled capture lookups).
- **Logistics & Automation:** Shiprocket webhook endpoints, WhatsApp Business API / Transactional Email, Unified Telegram Operations Bot.

## Commercial Gifting Differentiators

- **PDP-First Presentation & Real-Time Logistics:** High-clarity gift presentation visuals, unboxing previews, transparent delivery fee thresholds, and dynamic cutoffs (e.g., *"Order within 1h 42m for Tomorrow Delivery"*) rendered natively on the PDP.
- **Continuous Availability Fulfillment Engine:** Standardized made-to-order availability model that eliminates disruptive out-of-stock hurdles and artificial scarcity timers.
- **Guest-First Collapsible Gifting Checkout:** Unblocked guest checkout flow with dynamic recipient-focused fields, cart/checkout gift controls, and a frictionless post-purchase account conversion mechanic.
- **Digital Unwrap Experience (QR Video & Audio):** Post-purchase media capture enabling customers to link video/audio notes. Operations outputs dynamic QR codes mapped to greeting cards, routing recipients to `/unwrap/:token` with reciprocal response mechanisms.
- **Addressless Gifting System:** Fronted capital collection allowing buyers to purchase gifts without recipient delivery details. Generates an address-capture link (`/claim/:token`) with suppressed financial metadata.
- **Intent-Aware Hybrid Discovery:** Robust natural language parser handling specific intent (e.g., *"birthday gift under 500"*), trigram typo matching (`pg_trgm`), segregated suggestion categories, and fallback routing to the Gift Finder.
- **AI-Assisted Operations & Unified Telegram Suite:** Dynamic Admin AI Agent Bar executing an interview pattern, dry-run previews, and single-click rollbacks via strict Tool Registries; Telegram Bot for inventory toggling and live support escalation.

## Always-Available Stock Policy

Giftology operates predominantly via continuous supply and made-to-order execution across all operational phases:

- **Schema Architecture:** Retain historical `stock_quantity` columns non-destructively. Extend `product_variants` with `track_inventory BOOLEAN DEFAULT false` and `is_available BOOLEAN DEFAULT true`.
- **Storefront Behavior:** When `track_inventory = false` and `is_available = true`, enforce positive availability states across UI layers (e.g., *"Available · Ready to Personalize"*). Suppress low-stock banners and prevent button lockouts.
- **Checkout Engine:** Transactions fail validation only when `product.status != 'active'` or `variant.is_available = false`. Bypass transactional lock steps (`stock_reservations`) when `track_inventory = false`. Strict inventory holds are reserved solely for finite product runs.
- **Ingestion Pipelines:** The AI listing service defaults product onboarding parameters to `track_inventory = false` and `is_available = true`. Missing inventory figures must not interrupt listing jobs.
- **Admin Overrides:** Centralized toggle controls across the administrative console, Telegram bot, and AI Assistant to pause or reinstate SKU availability instantly.

## Non-Negotiable Engineering Guardrails

- **Zero Destructive DB Operations:** Strict prohibition on `DROP TABLE`, `TRUNCATE`, or destructive column manipulations. Halt execution upon unmitigated data loss risks.
- **Entity Verification First:** Inspect schema snapshots prior to writing migration scripts to eliminate duplicate tables or redundant indexes.
- **Zero Client-Side Financial Trust:** Pricing recalculation, promotional validation, reward logic, and settlement handshakes execute strictly within backend boundaries.
- **Constrained AI Operations:** Agent interfaces must invoke operations via an allowlisted, authenticated, and role-checked Tool Registry. Arbitrary execution of untracked SQL strings is banned.
- **Production Integrity & No Mock Features:** Every administrative hook, button, and dynamic element must wire to functional systems. Clearly handle missing integration credentials via fallback flows without breaking base capabilities.
- **Secret Isolation:** API secrets and private credentials belong exclusively within Supabase Edge Function Secrets. Client environments must ingest only `VITE_*` public keys.
- **Mobile & iOS Optimization:** Standard design targets span 375px–430px viewports. Implement dynamic viewport heights (`100dvh`), handle hardware boundaries (`env(safe-area-inset-*)`), restrict input typography to $\ge$16px to prevent iOS auto-zoom, and enforce 44x44px minimum touch targets.
- **Protected Environments:** Local/staging execution must validate all schema updates and migration chains prior to production deployment.

## Master Environment Variables & Secrets Reference

### Frontend Public Environment (`.env`)

- `VITE_SUPABASE_URL`
- `VITE_SUPABASE_ANON_KEY`
- `VITE_RAZORPAY_KEY_ID`
- `VITE_SITE_URL`
- `VITE_SENTRY_DSN` *(Optional)*

### Supabase Edge Function Secrets (Server-Side Only)

| Domain | Key Identifier |
| --- | --- |
| **Database & Auth** | `SUPABASE_SERVICE_ROLE_KEY` |
| **Payment Rails** | `RAZORPAY_KEY_ID`, `RAZORPAY_KEY_SECRET`, `RAZORPAY_WEBHOOK_SECRET` |
| **Fulfillment** | `SHIPROCKET_EMAIL`, `SHIPROCKET_PASSWORD`, `SHIPROCKET_WEBHOOK_API_KEY` |
| **Messaging** | `WHATSAPP_API_TOKEN`, `WHATSAPP_PHONE_NUMBER_ID` |
| **Admin Operations** | `TELEGRAM_BOT_TOKEN`, `TELEGRAM_WEBHOOK_SECRET` |
| **AI Subsystems** | `AI_LLM_API_KEY`, `AI_IMAGE_STUDIO_API_KEY` *(Optional)* |
