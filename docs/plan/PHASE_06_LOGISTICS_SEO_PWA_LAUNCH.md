# PHASE 6: LOGISTICS, WHATSAPP AUTOMATION, SEO, SAFE PWA & PRODUCTION LAUNCH

**Prerequisite:** Phases 1–5E fully approved and merged. Cross-reference configuration parameters with `00_MASTER_CONTEXT.md`.

## Architectural Objective

Integrate resilient Indian domestic logistics via Shiprocket, deploy end-to-end transactional and retention WhatsApp Business automation with strict price-privacy guardrails, achieve sub-2.5s mobile Core Web Vitals via technical SEO hardening, configure a leak-proof PWA service worker with explicit zero-cache boundaries for transactional state, and execute a verified zero-downtime cutover to production.

## Step 1: Shiprocket Logistics & Branded WhatsApp Notifications

### 1.1 Edge Functions & Webhook Routing Architecture

Indian logistics webhooks must bypass edge security vendor path-filtering while maintaining cryptographically authenticated ingestion.

- **Webhook Path Obfuscation:** Shiprocket webhook ingestion must **never** include restricted substrings (`shiprocket`, `kartrocket`, `sr`, `kr`) in the URL path. Route ingestion via `/functions/v1/logistics-tracking-hook`.
- **Signature & Secret Authentication:** Inbound payloads must validate against the shared header `x-api-key` matching the vault secret `SHIPROCKET_WEBHOOK_SECRET`. Return HTTP `401 Unauthorized` immediately on mismatch.
- **Fast Ack & Execution Decoupling:** Shiprocket servers enforce strict timeout thresholds. Webhooks must return HTTP `200 OK` within 400ms after schema validation, delegating persistence and fan-out to asynchronous Supabase Edge runtime tasks.
- **Idempotent State Management:** Deduplicate incoming tracking events using the composite unique key `(awb_code, status)`. Record raw inbound payloads to `logistics_webhook_logs`, update the `shipments` table, and append an immutable event entry to `order_status_history`.

| Field Name | Type | Constraint | Description |
| --- | --- | --- | --- |
| `awb_code` | VARCHAR(64) | NOT NULL, INDEXED | Carrier tracking identifier |
| `status` | VARCHAR(32) | NOT NULL | Normalized delivery milestone code |
| `shipment_id` | UUID | FK -> shipments.id | Foreign key reference to order shipment |
| `scanned_location` | TEXT | NULLABLE | Geographic transit hub or delivery station |
| `carrier_timestamp` | TIMESTAMPTZ | NOT NULL | Source event generation timestamp |

### 1.2 Branded WhatsApp Business & NDR Automation

Deliver real-time transactional transparency via Meta Cloud API / WhatsApp Business API partners.

- **Strict Gifting Privacy Guardrail:** Under no circumstance may a WhatsApp message sent to a recipient phone number (`send_to_recipient = true`) contain checkout pricing, line-item totals, promotional discounts, or invoice links. All financial data must be routed exclusively to the verified billing phone number.
- **Template Catalog & Trigger Rules:**
  - `gift_order_confirmed`: Dispatched to purchaser upon successful Razorpay settlement. Includes itemized invoice, estimated delivery window, and QR tracking portal link.
  - `gift_dispatched`: Dispatched when carrier marks shipment as picked up. Includes AWB and live courier tracking link.
  - `gift_out_for_delivery`: Dispatched day-of delivery to both purchaser and recipient (without price tags). Includes delivery agent OTP instructions if applicable.
  - `gift_delivered`: Final confirmation dispatched upon successful doorstep handover. Triggers recipient unwrap push notification.
  - `gift_recipient_claimed`: Informs purchaser that their personalized digital QR card has been scanned and unwrapped by the recipient.
  - `support_reply_ready`: Triggered when an operator replies to an escalated thread via Telegram Command Center (Phase 5E offline customer recovery).
  - `ndr_action_required`: Non-Delivery Report recovery workflow. Automatically triggered upon carrier `UNDELIVERED` / `ATTEMPTED_FAILED` webhook scan. Sends an interactive WhatsApp message prompting the buyer/recipient to provide an updated landmark, alternate phone number, or select a preferred re-attempt date.

### 1.3 Retention Engine (pg_cron & Edge Functions)

Automate revenue recovery and long-term customer gifting cadences directly within Postgres.

- **Abandoned Cart Recovery:** A `pg_cron` schedule executes every 15 minutes checking `carts` where `updated_at < NOW() - INTERVAL '2 hours'`, `status = 'active'`, and `abandoned_reminder_sent_at IS NULL`. Invokes Edge Function `send-cart-recovery` generating a secure, single-click checkout deep link pre-hydrating items and personalization state.
- **Annual Gifting Calendar Reminders:** A `pg_cron` task runs daily at 09:00 IST checking `gift_reminders`. Identifies upcoming dates at exactly 7 days and 2 days prior to the registered occasion. Emits automated WhatsApp reminders containing pre-filtered Gift Finder category recommendation links tailored to the recipient's recorded persona.

## Step 2: Technical SEO & Core Web Vitals Optimization

### 2.1 Meta Scaffolding & Dynamic Head Architecture

Ensure full crawler parity across Single Page Application routes:

- **Dynamic OpenGraph / Twitter Cards:** PDP routes dynamically render rich cards using server-rendered edge meta injection, embedding the product's primary hero image (1200x630 format), localized title, dynamic inventory availability, and ₹ INR pricing schema.
- **Canonical Enforcement:** Normalize URLs across trailing slashes, pagination, and Gift Finder query parameters to prevent duplicate indexing penalties.
- **Robots Configuration (**`robots.txt`**):** Explicitly allow indexing of root, catalog, and collections. Disallow crawling of internal or transactional routes: `/admin/*`, `/checkout/*`, `/account/*`, `/unwrap/*`, and `/claim/*`.
- **Automated Sitemap Generation (**`sitemap.xml`**):** Edge-rendered XML listing all active, published PDPs, primary gift category landing routes, and curated collection hubs. Regenerated continuously on catalog mutations.

### 2.2 Semantic Structured Data (JSON-LD)

Inject schema markup on every relevant route:

- **Organization Schema:** Declares brand entity, primary logo asset, support contact endpoints, and social graph links on root `/`.
- **BreadcrumbList:** Explicit parent-child navigation hierarchies embedded on all PDPs and collection listing pages.
- **Product Schema:** Injected dynamically on every PDP including `name`, `image`, `description`, `sku`, `brand`, `offers` (pricing, availability, priceCurrency: `INR`), and nested `aggregateRating` based on verified customer unwrap feedback.

### 2.3 Core Web Vitals Mobile Performance Budget (4G Network)

All client assets must comply with Google Core Web Vitals budgets on simulated 4G mobile profiles (Slow 4G / 1.6 Mbps down, 750 kbps up, 150ms RTT):

- **Largest Contentful Paint (LCP) < 2.5s:**
  - Primary hero and PDP showcase images must use Supabase Image Transformation parameters (`format=webp`, `quality=80`, responsive `srcset`).
  - Hero image element must carry explicit `fetchpriority="high"` and bypass lazy-loading mechanisms.
  - Zero render-blocking third-party scripts loaded in head.
- **Cumulative Layout Shift (CLS) < 0.05:**
  - All media containers must maintain fixed CSS `aspect-ratio: 4 / 5` boxes to reserve viewport dimensions before hydration.
  - System fallbacks for web fonts utilizing `font-display: swap` with matched metrics (`size-adjust`) to eliminate layout reflows during typography swap.
- **Interaction to Next Paint (INP) < 200ms:**
  - Break heavy client-side personalization manipulation into non-blocking chunks using `requestIdleCallback` and web workers.
  - Event handlers on interactive drawers, color pickers, and live canvas previews debounced to maintain input responsiveness.

## Step 3: Security-Hardened Progressive Web App (PWA)

### 3.1 Web App Manifest Specification

Deploy a zero-friction PWA experience using `vite-plugin-pwa` (Workbox) that complements the native mobile browser experience without aggressive installation gating.

```json
{
  "name": "Giftology | Curated Gifting",
  "short_name": "Giftology",
  "description": "Artisanal gifts and interactive unwrap experiences.",
  "start_url": "/?source=pwa",
  "display": "standalone",
  "background_color": "#FAF8F5",
  "theme_color": "#B45B3E",
  "icons": [
    {
      "src": "/icons/icon-192x192.png",
      "sizes": "192x192",
      "type": "image/png",
      "purpose": "any maskable"
    },
    {
      "src": "/icons/icon-512x512.png",
      "sizes": "512x512",
      "type": "image/png",
      "purpose": "any maskable"
    }
  ]
}
```

---

- **Install Prompt UX:** Defer ambient installation prompts. Surface a non-intrusive banner only after a meaningful engagement milestone (e.g., viewing 3+ PDPs or completing an order). Mobile web browsing must remain 100% accessible and functional without installation.
- **Offline Fallback:** If client network disconnects unexpectedly, serve an branded offline interface displaying previously cached order tracking receipts and emergency support links.

### 3.2 Service Worker Strict Security Cache Boundaries

To prevent cross-user data leakage and ensure PCI-DSS/personalization compliance, configure Workbox routing with zero exceptions:

- **Stale-While-Revalidate / Cache-First:** Restricted solely to static assets (`/assets/*.js`, `/assets/*.css`), Google Fonts, and public, unpersonalized catalog images (`/storage/v1/object/public/catalog/*`).
- **NetworkOnly (ABSOLUTE ZERO LOCAL CACHE):** The service worker must completely bypass interception and forbid browser/disk caching for:
  - `/auth/*` (Authentication sessions, OAuth tokens, Magic Links)
  - `/rest/v1/orders*` & `/rest/v1/carts*` (Customer financial history and sessions)
  - `/rest/v1/profiles*` (PII, saved shipping addresses, contact numbers)
  - `/rest/v1/gift_personalizations*` (Private messages, uploaded photos, voice notes)
  - `/rest/v1/support_*` (Customer-to-operator support exchanges)
  - `/functions/v1/*` (All Edge Function executions and webhooks)
  - All Razorpay payment handoff and script endpoints
  - All `/admin/*` administrative portals and control dashboards

## Step 4: Production Readiness & Cutover Protocol (`docs/LAUNCH_CHECKLIST.md`)

### 4.1 Exhaustive Security Audit

Execute prior to initiating production domain re-pointing:

1. **Static Bundle Secret Scanning:** Run automated scan across `dist/` artifacts (`grep -rnE "(supabase_service_role|razorpay_secret|telegram_bot_token|shiprocket_password)" dist/`) to verify that zero privileged environment variables leaked into client-side bundles.
2. **Row Level Security (RLS) Penetration Testing:** Execute automated test suite validating that an authenticated non-admin token cannot read or query rows from `support_messages`, `gift_personalizations`, `shipments`, or `orders` belonging to foreign UUIDs.
3. **Webhook Tamper Verification:** Inject forged payloads lacking valid signatures to `/functions/v1/payment-webhook`, `/functions/v1/logistics-tracking-hook`, and `/functions/v1/telegram-command-hook`. Confirm all reject with HTTP `401 Unauthorized` or `403 Forbidden`.
4. **Storage Object ACL Verification:** Ensure buckets `personalization-uploads` and `unwrap-media` are marked strictly `private`. Verify that all image access relies on signed URLs with a maximum lifespan of 15 minutes.

### 4.2 Real-Device Mobile Matrix QA

Validate the entire customer funnel across physical devices (Home -> Gift Finder -> PDP Personalization -> Support Escalation -> Cart -> Razorpay -> Confirmation -> QR Unwrap):

- **Notched iOS Safari (iPhone 13/14/15/16 Pro):**
  - Viewport accommodates safe-area insets (`env(safe-area-inset-top)`, `env(safe-area-inset-bottom)`).
  - Fixed bottom bars clear Safari collapsing navigation controls and home indicator.
  - Form inputs use minimum 16px font sizes to prevent iOS Safari auto-zoom reflows.
- **Android Chrome (Pixel, Samsung Galaxy):**
  - Touch inertia and overscroll behavior validated across slide-out drawers and bottom sheets.
  - Razorpay checkout handoff seamlessly passes intent to UPI applications (GPay, PhonePe, Paytm) and successfully returns to confirmation upon completion.
- **Tablet & Desktop Form Factors:**
  - Multi-column responsiveness, split-screen personalization previews, and high-DPI asset rendering verified at 768px, 1024px, 1440px, and 1920px breakpoints.

### 4.3 Zero-Downtime Production Cutover Sequence

Execute during designated low-traffic deployment window:

```
[Production Snapshot] ──> [Additive Migrations] ──> [Edge Secrets Vault] ──> [Frontend DNS / CDN] ──> [Live Smoke Tests]
```

---

1. **Database Snapshot:** Create and verify a physical and logical backup snapshot of the production PostgreSQL database.
2. **Additive Migration Deployment:** Apply production database migrations. Ensure all schema alterations are purely additive, keeping legacy 1.0 tables and columns functional until client traffic fully resolves to 2.0.
3. **Secret Injection:** Sync all verified production environment variables into Supabase Vault (`SHIPROCKET_WEBHOOK_SECRET`, `RAZORPAY_KEY_SECRET`, `TELEGRAM_BOT_TOKEN`, `META_WA_ACCESS_TOKEN`).
4. **CDN Edge Deployment:** Cut over DNS / Vercel edge routes to point to the production Giftology 2.0 deployment. Initialize Sentry error reporting, performance monitoring, and analytics tracking.
5. **Live Smoke Validation:**
  - **Financial:** Conduct 1 real ₹1 live transaction via UPI, verify automatic creation of order records, trigger a live webhook dispatch, and issue an immediate API refund.
  - **Autonomous Pipeline:** Execute a live Telegram product listing command; confirm AI auto-categorization and staging draft creation.
  - **Support Chat Relay:** Post a message to support chat from an incognito client session; verify immediate delivery to Telegram owner chat, submit an operator reply from Telegram, and confirm live relay back to the customer web chat.

## Phase 6 Definition of Done (Quality Gate)

To achieve sign-off for Phase 6 and complete the production launch, every criterion listed below must be certified:

- Shiprocket webhooks ingest securely via path-obfuscated endpoint, update tracking states, and fire deduplicated, price-sanitized WhatsApp notifications.
- Google Lighthouse Mobile score achieves minimum thresholds on production PDPs: **Performance: 90+**, **Accessibility: 95+**, **Best Practices: 95+**, **SEO: 95+**.
- Service worker adheres strictly to cache boundaries, proving 0% cache hit rate on personal, order, support, payment, and administrative APIs.
- Complete production database snapshot archived, ₹1 live transaction + full refund verified, Telegram Command Center verified live, and Sentry zero-error status confirmed.
