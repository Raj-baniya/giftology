# PHASE 1: REPOSITORY AUDIT & NON-DESTRUCTIVE DATABASE EVOLUTION

Prerequisite: Read `00_MASTER_CONTEXT.md`. Do NOT build UI pages in this phase.

## Objective

Inspect the live repository and Supabase schema, produce a verified preservation audit, author safe additive SQL migrations covering all Giftology 2.0 capabilities, harden Row Level Security (RLS) and private Storage buckets, execute idempotent backfills, and regenerate TypeScript database types.

## Step 1: Live Codebase & Schema Audit (`docs/AUDIT_REPORT.md`)

Execute a comprehensive inspection of the full repository and existing Supabase instances. Generate and commit docs/AUDIT_REPORT.md covering the following four operational audit tracks:

### 1. Schema Topology, Constraints & Foreign Keys

Map exact structural declarations across all existing database tables, identifying:

- Primary key and foreign key data types (`uuid` vs. `bigint` / `integer`).
- Active constraints (`CHECK`, `NOT NULL`, `FOREIGN KEY ... ON DELETE`).
- Existing indexes (B-Tree, GIN, unique expressions).
- Triggers and custom PostgreSQL Functions / Remote Procedure Calls (RPCs).
- RLS policies and evaluation conditions.
- Evaluated entities: `profiles`, `categories`, `subcategories`, `products`, `product_variants`, `reviews`, `orders`, `order_items`, `settings`, and all legacy Play/gamification tables.

### 2. Pricing & Inventory Coherence

- Document existing pricing resolution paths (`products.price` vs. `product_variants.price`).
- Flag redundant or conflicting stock counters (e.g., `products.stock` alongside `product_variants.stock_quantity`).
- Define authoritative mapping to ensure single-source-of-truth inventory resolution.

### 3. Auth, RBAC, Storage & Payment Integrity

- Trace Supabase Auth state propagation and evaluate `profiles` role resolution.
- Audit administrative elevation guards; identify client-side trust vectors or bypass risks.
- Audit private vs. public Supabase Storage bucket configurations and access policies.
- Trace Razorpay order generation, signature verification, and webhook fulfillment handlers; flag exposed credentials or unverified callbacks.

### 4. Codebase Preservation Map

Catalog all repository routes, components, and libraries into one of two operational categories:

- **Preserve & Leverage:** High-value domain utilities, calculation logic (pricing, cart, discounts), sanitizers, and database abstraction clients.
- **Deprecate & Retire:** Outdated user interfaces, brittle legacy mutations, and components redundant under the Giftology 2.0 architecture.

*Pause Gate:* If unexpected schema conflicts, structural regressions, or data type collisions emerge, stop immediately to resolve topology deviations prior to drafting migrations.

## Step 2: Safe Additive Schema Migrations (`supabase/migrations/`)

All migrations must strictly match existing primary/foreign key data types and use non-destructive operations (`ALTER TABLE ... ADD COLUMN IF NOT EXISTS`, conditional index generation, and guarded table provisioning).

### A. Extend Existing Tables

```sql
-- Profiles: Customer details, RBAC, and loyalty state
ALTER TABLE profiles 
  ADD COLUMN IF NOT EXISTS phone TEXT,
  ADD COLUMN IF NOT EXISTS default_address_id UUID,
  ADD COLUMN IF NOT EXISTS gifting_preferences JSONB DEFAULT '{}'::jsonb,
  ADD COLUMN IF NOT EXISTS loyalty_points_balance INTEGER DEFAULT 0,
  ADD COLUMN IF NOT EXISTS role TEXT DEFAULT 'customer',
  ADD COLUMN IF NOT EXISTS updated_at TIMESTAMPTZ DEFAULT now();

-- Products: Slugs, gifting capabilities, metadata, and full-text search
ALTER TABLE products 
  ADD COLUMN IF NOT EXISTS slug TEXT UNIQUE,
  ADD COLUMN IF NOT EXISTS status TEXT DEFAULT 'active',
  ADD COLUMN IF NOT EXISTS is_personalizable BOOLEAN DEFAULT false,
  ADD COLUMN IF NOT EXISTS personalization_schema JSONB,
  ADD COLUMN IF NOT EXISTS delivery_sla_days INTEGER DEFAULT 3,
  ADD COLUMN IF NOT EXISTS same_day_eligible BOOLEAN DEFAULT false,
  ADD COLUMN IF NOT EXISTS is_hamper_eligible BOOLEAN DEFAULT false,
  ADD COLUMN IF NOT EXISTS gift_box_preview_url TEXT,
  ADD COLUMN IF NOT EXISTS showcase_video_url TEXT,
  ADD COLUMN IF NOT EXISTS dimensions_care JSONB,
  ADD COLUMN IF NOT EXISTS seo_title TEXT,
  ADD COLUMN IF NOT EXISTS seo_description TEXT,
  ADD COLUMN IF NOT EXISTS search_vector TSVECTOR;

-- Product Variants: SKU management, inventory thresholds, and dimensions
ALTER TABLE product_variants 
  ADD COLUMN IF NOT EXISTS sku TEXT UNIQUE,
  ADD COLUMN IF NOT EXISTS compare_at_price NUMERIC(10,2),
  ADD COLUMN IF NOT EXISTS is_available BOOLEAN DEFAULT true,
  ADD COLUMN IF NOT EXISTS track_inventory BOOLEAN DEFAULT false,
  ADD COLUMN IF NOT EXISTS stock_quantity INTEGER DEFAULT 0,
  ADD COLUMN IF NOT EXISTS reserved_quantity INTEGER DEFAULT 0,
  ADD COLUMN IF NOT EXISTS low_stock_threshold INTEGER DEFAULT 5,
  ADD COLUMN IF NOT EXISTS weight_grams INTEGER,
  ADD COLUMN IF NOT EXISTS attributes JSONB DEFAULT '{}'::jsonb;

-- Orders: Gifting configurations, addressless workflow, scheduling, and snapshots
ALTER TABLE orders 
  ADD COLUMN IF NOT EXISTS order_number TEXT UNIQUE,
  ADD COLUMN IF NOT EXISTS is_gift BOOLEAN DEFAULT false,
  ADD COLUMN IF NOT EXISTS send_to_recipient BOOLEAN DEFAULT false,
  ADD COLUMN IF NOT EXISTS hide_price_on_invoice BOOLEAN DEFAULT true,
  ADD COLUMN IF NOT EXISTS is_addressless_gift BOOLEAN DEFAULT false,
  ADD COLUMN IF NOT EXISTS scheduled_delivery_date DATE,
  ADD COLUMN IF NOT EXISTS delivery_slot TEXT,
  ADD COLUMN IF NOT EXISTS coupon_id UUID,
  ADD COLUMN IF NOT EXISTS discount_amount NUMERIC(10,2) DEFAULT 0,
  ADD COLUMN IF NOT EXISTS shipping_amount NUMERIC(10,2) DEFAULT 0,
  ADD COLUMN IF NOT EXISTS loyalty_points_used INTEGER DEFAULT 0,
  ADD COLUMN IF NOT EXISTS payment_status TEXT DEFAULT 'pending',
  ADD COLUMN IF NOT EXISTS fulfillment_status TEXT DEFAULT 'pending',
  ADD COLUMN IF NOT EXISTS shipping_address_snapshot JSONB,
  ADD COLUMN IF NOT EXISTS recipient_contact JSONB;

-- Order Items: Historical immutable snapshots and personalization captures
ALTER TABLE order_items 
  ADD COLUMN IF NOT EXISTS product_title_snapshot TEXT,
  ADD COLUMN IF NOT EXISTS variant_snapshot JSONB,
  ADD COLUMN IF NOT EXISTS unit_price_snapshot NUMERIC(10,2),
  ADD COLUMN IF NOT EXISTS tax_amount NUMERIC(10,2) DEFAULT 0,
  ADD COLUMN IF NOT EXISTS personalization_snapshot JSONB;

-- Reviews: Moderation workflows and gifting categorization
ALTER TABLE reviews 
  ADD COLUMN IF NOT EXISTS order_item_id UUID,
  ADD COLUMN IF NOT EXISTS is_verified_purchase BOOLEAN DEFAULT false,
  ADD COLUMN IF NOT EXISTS moderation_status TEXT DEFAULT 'pending',
  ADD COLUMN IF NOT EXISTS recipient_tag TEXT,
  ADD COLUMN IF NOT EXISTS occasion_tag TEXT,
  ADD COLUMN IF NOT EXISTS media_urls TEXT[] DEFAULT '{}';

-- Settings: Explicit visibility control
ALTER TABLE settings 
  ADD COLUMN IF NOT EXISTS is_public BOOLEAN DEFAULT false;
```

---

### B. New Capability Tables

#### 1. Discovery, Curation & Hamper Engine

- `gift_tags`: Controlled taxonomy for search and gifting discovery (`id`, `slug UNIQUE`, `label`, `group_type CHECK IN ('occasion','recipient','relationship','personality','interest','urgency')`, `icon`, `sort_order`, `is_active`).
- `product_gift_tags`: Weighted discovery mapping (`product_id`, `tag_id`, `relevance_weight SMALLINT DEFAULT 5`, `PRIMARY KEY (product_id, tag_id)`).
- `collections`: Curated, seasonal, and drop groupings (`id`, `slug UNIQUE`, `title`, `subtitle`, `editorial_copy`, `banner_url`, `collection_type CHECK IN ('curated','seasonal','limited','budget','premium','last_minute')`, `starts_at`, `ends_at`, `is_active`).
- `collection_products`: Join table governing sequence (`collection_id`, `product_id`, `sort_order`, `PRIMARY KEY (collection_id, product_id)`).
- `hamper_templates`: Base configuration for dynamic gift box generation (`id`, `slug UNIQUE`, `title`, `description`, `box_image_url`, `base_price`, `min_items`, `max_items`, `bundle_discount_pct`, `is_active`).

#### 2. Personalization, QR Digital Unwrap & Addressless Claims

- `gift_addons`: Addon options including cards, wraps, and media services (`id`, `type CHECK IN ('wrap','greeting_card','qr_video_card','ribbon')`, `title`, `description`, `preview_url`, `price`, `is_active`).
- `gift_personalizations`: Specific customizations tied to carts or orders (`id`, `cart_item_id`, `order_item_id`, `recipient_name`, `sender_name`, `gift_message`, `photo_storage_path`, `addon_ids`, `custom_fields JSONB`, `proof_status CHECK IN ('pending','approved','needs_revision')`).
- `gift_unwrap_cards`: Secure digital unwrap experience records (`id`, `order_id`, `token TEXT UNIQUE`, `media_type CHECK IN ('video','audio','animated_note')`, `media_storage_path`, `theme`, `message_text`, `sender_name`, `recipient_name`, `thank_you_reply`, `scan_count INTEGER DEFAULT 0`, `first_scanned_at TIMESTAMPTZ`).
- `gift_claims`: Recipient coordination for addressless checkout (`id`, `order_id`, `claim_token TEXT UNIQUE`, `recipient_name`, `recipient_phone`, `expires_at TIMESTAMPTZ`, `claimed_at TIMESTAMPTZ`, `claimed_address JSONB`, `preferred_delivery_date DATE`, `status CHECK IN ('pending','claimed','expired')`).

#### 3. Cart, Wishlist & Gifting Calendar

- `carts`: Ephemeral cart store supporting guest-to-user migrations (`id`, `user_id`, `guest_token TEXT UNIQUE`, `coupon_code`, `abandoned_reminder_sent_at TIMESTAMPTZ`, `updated_at TIMESTAMPTZ`).
- `cart_items`: Cart items including custom hampers (`id`, `cart_id`, `product_id`, `variant_id`, `quantity`, `hamper_config JSONB`, `created_at TIMESTAMPTZ`).
- `wishlists`: Persisted items for authenticated profiles (`id`, `user_id`, `product_id`, `variant_id`, `created_at TIMESTAMPTZ`).
- `gift_reminders`: Automated date tracking (`id`, `user_id`, `recipient_name`, `relationship`, `occasion`, `event_date DATE`, `budget_tier`, `notify_days_before INTEGER[] DEFAULT '{7,2}'`, `last_notified_year INTEGER`).

#### 4. Inventory Ledger & Stock Reservations

- `inventory_transactions`: Immutable stock ledger (`id`, `variant_id`, `delta INTEGER`, `reason CHECK IN ('sale','restock','return','manual_adjustment','reservation_release')`, `reference_id`, `actor_id`, `notes`, `created_at TIMESTAMPTZ`).
- `stock_reservations`: TTL-based reservations during checkout (`id`, `order_id`, `variant_id`, `quantity INTEGER`, `expires_at TIMESTAMPTZ`, `status CHECK IN ('active','committed','released')`). Applies only when `product_variants.track_inventory = true`.

#### 5. Payments, Fulfillment & Operational Governance

- `payments`: Comprehensive payment audit table.
- `payment_webhook_events`: Ingestion audit log with `provider_event_id TEXT UNIQUE` constraint to guarantee idempotent handling.
- `refunds`: Refund tracking linked to orders and payment gateways.
- `shipments`: Courier execution details (`order_id`, `provider`, `awb_code`, `courier_name`, `tracking_url`, `status`, `ndr_status`, `raw_events JSONB`, `updated_at`).
- `order_status_history`: Timestamped state transition timeline.
- `return_requests`: Customer returns and reverse logistics tracking.
- `delivery_addresses`: Stored user delivery locations.
- `coupons` & `coupon_redemptions`: Discount tracking and usage verification.
- `loyalty_transactions`: Gamification ledger bridging legacy points systems.
- `notifications`: User notification delivery records.
- `admin_activity_logs`: Immutable audit logging of administrative changes.

#### 6. AI Product Studio & FinOps (Phase 5B)

- `product_intake_jobs`: Background pipeline coordinator for catalog import.
- `product_intake_items`: Extracted intake products containing a GIN-indexed `source_hashes` column for SHA-256 asset deduplication.
- `ai_usage_ledger`: Cost and token tracking across inference calls.

#### 7. Admin AI Automations (Phase 5C)

- `admin_automations`: Configured scheduled tasks and dynamic automations.
- `admin_automation_runs`: Execution status, metrics, and error logs.
- `admin_automation_snapshots`: Snapshot storage for undo/rollback capability.

#### 8. Unified Telegram Control (Phase 5D)

- `telegram_authorized_users`: Whitelisted operational operators and chat IDs.
- `telegram_media_buffer`: Staged multi-part image and document buffers.
- `telegram_callback_nonces`: Single-use nonces securing operational buttons.
- `telegram_agent_sessions`: Contextual thread memory and state machines.

#### 9. AI Support Concierge & Owner Escalation Relay (Phase 5E)

- `support_conversations`: Ticket lifecycle and guest session linkage.
- `support_messages`: Bi-directional dialogue records with metadata.
- `support_knowledge_base`: Vectorized FAQ documents and merchant policies.

## Step 3: Security, RLS & Private Storage

### Row Level Security (RLS) Baseline

Enable RLS across all database tables. All policies default to complete denial unless explicitly granted.

```sql
-- Helper Functions (SECURITY DEFINER)
CREATE OR REPLACE FUNCTION is_admin() 
RETURNS BOOLEAN 
SECURITY DEFINER 
SET search_path = public
LANGUAGE plpgsql AS $$
BEGIN
  RETURN EXISTS (
    SELECT 1 FROM profiles 
    WHERE id = auth.uid() 
      AND role IN ('super_admin', 'operations', 'catalog_manager', 'support')
  );
END;
$$;

CREATE OR REPLACE FUNCTION has_staff_role(required_role TEXT) 
RETURNS BOOLEAN 
SECURITY DEFINER 
SET search_path = public
LANGUAGE plpgsql AS $$
BEGIN
  RETURN EXISTS (
    SELECT 1 FROM profiles 
    WHERE id = auth.uid() 
      AND (role = 'super_admin' OR role = required_role)
  );
END;
$$;
```

---

### Self-Escalation Guards

Users are explicitly prevented from updating their own privileged fields via column-level checks or BEFORE UPDATE triggers:

- Disallow non-admin changes to `profiles.role`.
- Disallow non-admin modifications to `profiles.loyalty_points_balance`.

### Anonymous & Customer Access Boundaries

- **Anonymous Access:** Restricted strictly to active catalog entities (`products.status = 'active'`), published reviews (`moderation_status = 'approved'`), active tags, collections, and addons, public knowledge base entries, and settings where `is_public = true`.
- **Support Channel Boundary:** Authenticated customers or guests matching a signed `guest_token` may read `support_messages` entries ONLY where `sender_type != 'owner_instruction'`. The `raw_owner_instruction` field is strictly omitted from customer read models via RLS column projections or secure views.

### Storage Infrastructure & Buckets

| Bucket Name | Access Policy | Allowed MIME Types | File Size Limit |
| --- | --- | --- | --- |
| `personalization-uploads` | Private | `image/jpeg`, `image/png`, `image/webp` | 5 MB |
| `unwrap-media` | Scoped via Card Token | `video/mp4`, `video/webm`, `audio/mp4`, `audio/mpeg` | 25 MB |
| `intake-raw` | Private (Admin Only) | All image/document formats | 50 MB |

## Step 4: Idempotent Backfills & Type Generation

### PostgreSQL Extension Provisioning

```sql
CREATE EXTENSION IF NOT EXISTS "pg_trgm";
```

---

### Search Vector Triggers

Implement automated document indexing for high-performance fuzzy catalog discovery:

```sql
CREATE OR REPLACE FUNCTION fn_products_search_vector_update() 
RETURNS TRIGGER LANGUAGE plpgsql AS $$
BEGIN
  NEW.search_vector := 
    setweight(to_tsvector('english', coalesce(NEW.title, '')), 'A') ||
    setweight(to_tsvector('english', coalesce(NEW.seo_title, '')), 'B') ||
    setweight(to_tsvector('english', coalesce(NEW.seo_description, '')), 'C');
  RETURN NEW;
END;
$$;

DROP TRIGGER IF EXISTS trg_products_search_vector ON products;
CREATE TRIGGER trg_products_search_vector
  BEFORE INSERT OR UPDATE OF title, seo_title, seo_description
  ON products
  FOR EACH ROW
  EXECUTE FUNCTION fn_products_search_vector_update();
```

---

### Idempotent Backfill Migration

1. **Slug Generation:** Generate URL-safe identifiers for historical catalog records lacking a slug, ensuring unique constraint compliance:

```sql
UPDATE products 
SET slug = lower(regexp_replace(title, '[^a-zA-Z0-9]+', '-', 'g')) || '-' || substr(id::text, 1, 8)
WHERE slug IS NULL;
```

---

2. **Variant Ingestion:** For legacy products without an entry in `product_variants`, synthesize a default baseline variant to standardize inventory lookups:

```sql
INSERT INTO product_variants (product_id, sku, compare_at_price, is_available, track_inventory, stock_quantity)
SELECT id, 'SKU-DEF-' || substr(id::text, 1, 8), NULL, true, false, 0
FROM products p
WHERE NOT EXISTS (
  SELECT 1 FROM product_variants pv WHERE pv.product_id = p.id
);
```

---

3. **Order Item Snapshots:** Populate historical `order_items` snapshots (`product_title_snapshot`, `unit_price_snapshot`) from parent product tables for legacy rows where snapshot columns are null.

### TypeScript Type Generation

Regenerate strict TypeScript definitions against the migrated schema via the Supabase CLI:

```bash
supabase gen types typescript --local > src/types/database.types.ts
```

---

## Phase 1 Definition of Done (Gate)

Before Phase 2 starts, all of the following completion criteria must be met:

- `docs/AUDIT_REPORT.md` is fully completed and verified against the live repository and database.
- All additive migrations execute cleanly in sequence against local and staging databases without errors or drops.
- Automated RLS integration tests pass across Anonymous, Customer A, Customer B, and Admin actors, confirming policy boundaries and the redaction of `owner_instruction` data.
- `src/types/database.types.ts` is generated, and the project passes clean compilation via `tsc --noEmit`.
