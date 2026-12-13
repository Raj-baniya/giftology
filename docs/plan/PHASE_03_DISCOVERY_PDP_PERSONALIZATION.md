# PHASE 3: EDITORIAL HOMEPAGE, GIFT FINDER, PDP, PERSONALIZATION & HAMPERS

## Executive Overview & Architectural Foundation

Phase 3 delivers the discovery-to-bag customer-facing experience. It translates data models from Phases 1–2 into a production storefront powered by live Supabase instances. The system enforces two non-negotiable architectural mandates: the Always-Available Stock Policy and **PDP-First Gifting Clarity**.

### Core Architecture & Gifting Policies

- **The Always-Available Stock Policy:** Products default to `track_inventory = false` and `is_available = true`. Under this state, the storefront treats items as continuously craftable or procurable on demand. The UI surfaces an affirmative status ("Available · Ready to Craft & Ship") and prohibits stock-out states, backorder warnings, or artificial countdown badges. Scarcity cues and decrement counters are restricted exclusively to items where administrators set `track_inventory = true`.
- **PDP-First Gifting Clarity:** Unboxing presentation, greeting cards, and personalization details must be established before checkout. Add-ons like QR video greetings must clarify workflows upfront: users purchase the feature at checkout and submit personal recordings post-order without delivery-window penalties.

```
┌────────────────────────────────────────────────────────────────────────┐
│                        SUPABASE POSTGRESQL LAYER                       │
│  ┌────────────────────────┐  ┌────────────────┐  ┌──────────────────┐  │
│  │ products & variants    │  │ gift_addons    │  │ hamper_templates │  │
│  │ (inventory/specs)      │  │ (media/cards)  │  │ (box specs)      │  │
│  └───────────┬────────────┘  └────────┬───────┘  └────────┬─────────┘  │
└──────────────┼────────────────────────┼───────────────────┼────────────┘
               ▼                        ▼                   ▼
┌────────────────────────────────────────────────────────────────────────┐
│                     APPLICATION WORKFLOW ROUTING                       │
│  • / (Editorial Flow)     • /shop & /collections  • /hampers/build     │
│  • /gift-finder (RPC)     • /products/:slug (PDP) • Storage: uploads   │
└────────────────────────────────────────────────────────────────────────┘
```

---

## Step 1: Editorial Intent-First Homepage (/)

The root route replaces standard e-commerce grid layouts with seven curated, story-driven sections.

### Section Breakdown & UI Behavior

- **1. Gifting Concierge Hero:** Combines an asymmetrical editorial layout with an interactive Quick Gift Bar. The bar accepts three inputs: Recipient (`recipient_slug`), Occasion (`occasion_slug`), and Target Budget (`max_price`). Selecting "Show Curated Gifts" transitions the user directly to `/gift-finder` with pre-populated URL parameters.
- **2. Shop by Real Moment (Asymmetric Lookbook Grid):** A multi-cell editorial grid mapping directly to lifestyle triggers:
  - *Under ₹500 That Feels Thoughtful:* High-margin, design-led entry keepsakes.
  - *For Someone Who Has Everything:* Highly customizable, artisanal, and bespoke items.
  - *Same-Day & Next-Day Saviors:* Pre-curated, fast-dispatch stock filtered by transit time.
  - *Milestone Anniversaries & Keepsakes:* Premium personalization lines with heirloom materials.
- **3. Interactive Gift Finder Spotlight:** An embedded, low-friction teaser that launches the 5-step interactive finder in under 20 seconds.
- **4. Personalization & QR Video Unwrap Showcase:** An asymmetrical split section showcasing live personalized engraving/embroidery, presentation gift-box packaging, and an interactive inline preview player demonstrating the recipient's QR Video Greeting Card experience.
- **5. Build Your Own Hamper Studio Banner:** A visual 3-step teaser module (Box Selection -> Curation -> Finishing Touches) providing direct navigation to `/hampers/build`.
- **6. Curated & Seasonal Collections:** Dynamically rendered product rows sourced directly from active Supabase `collections` and scheduled marketing tags.
- **7. Context-Rich Verified Reviews:** Social proof blocks enriched with contextual metadata schemas (e.g., *"Gifted to: Best Friend · Occasion: Birthday · Verified Purchase"*).

## Step 2: Intelligent Gift Finder (/gift-finder)

The Gift Finder runs on an optimized PostgreSQL Remote Procedure Call (RPC) that calculates a weighted multi-factor match against our product catalog.

### Database RPC Implementation

```sql
CREATE OR REPLACE FUNCTION recommend_gifts(
  p_recipient_slug VARCHAR DEFAULT NULL,
  p_occasion_slug  VARCHAR DEFAULT NULL,
  p_interest_slugs VARCHAR[] DEFAULT '{}',
  p_min_price      NUMERIC DEFAULT 0,
  p_max_price      NUMERIC DEFAULT 1000000,
  p_urgency_days   INT DEFAULT NULL,
  p_limit_count    INT DEFAULT 24,
  p_offset_count   INT DEFAULT 0
)
RETURNS TABLE (
  product_id UUID,
  title VARCHAR,
  slug VARCHAR,
  base_price NUMERIC,
  primary_image_url TEXT,
  match_score NUMERIC,
  fit_reason TEXT
) LANGUAGE plpgsql STABLE AS $$
BEGIN
  RETURN QUERY
  WITH matched_products AS (
    SELECT 
      p.id,
      p.title,
      p.slug,
      p.base_price,
      p.primary_image_url,
      p.lead_time_days,
      COALESCE(SUM(pgt.relevance_weight), 1.0) AS tag_weight,
      CASE 
        WHEN p_occasion_slug IS NOT NULL AND EXISTS (
          SELECT 1 FROM product_gift_tags t 
          WHERE t.product_id = p.id AND t.tag_slug = p_occasion_slug

        ) THEN 'Perfect for ' || REPLACE(INITCAP(p_occasion_slug), '-', ' ')
|---|array_length(p_interest_slugs, 1) > 0 AND EXISTS (
          SELECT 1 FROM product_gift_tags t 
          WHERE t.product_id = p.id AND t.tag_slug = ANY(p_interest_slugs)
        ) THEN 'Matches selected lifestyle interests'
        ELSE 'Top recommendation for this price range'
      END AS fit_label
    FROM products p
    LEFT JOIN product_gift_tags pgt ON p.id = pgt.product_id
    WHERE p.status = 'active'
      AND p.base_price BETWEEN p_min_price AND p_max_price
      AND (
        p.track_inventory = FALSE 
        OR EXISTS (
          SELECT 1 FROM product_variants pv 
          WHERE pv.product_id = p.id 
            AND pv.is_available = TRUE 
            AND pv.stock_quantity > 0
        )
      )
      AND (p_urgency_days IS NULL OR p.lead_time_days <= p_urgency_days)
      AND (
        p_recipient_slug IS NULL OR EXISTS (
          SELECT 1 FROM product_gift_tags t 
          WHERE t.product_id = p.id AND t.tag_slug = p_recipient_slug
        )
      )
    GROUP BY p.id, p.title, p.slug, p.base_price, p.primary_image_url, p.lead_time_days
  )
  SELECT 
    mp.id AS product_id,
    mp.title,
    mp.slug,
    mp.base_price,
    mp.primary_image_url,
    (mp.tag_weight * 10.0 + (1000.0 / (mp.lead_time_days + 1))) AS match_score,
    mp.fit_label AS fit_reason
  FROM matched_products mp
  ORDER BY match_score DESC
  LIMIT p_limit_count OFFSET p_offset_count;
END;
$$;
```

---

### Full-Viewport Step Flow Matrix

| Step Index | Step Parameter | Key Selections & UI Control | State Persistence |
| --- | --- | --- | --- |
| Step 1 | Recipient | Partner, Best Friend, Parents, Colleague, Kids | `?recipient=partner` |
| Step 2 | Occasion | Birthday, Anniversary, Wedding, Housewarming, Just Because | `&occasion=anniversary` |
| Step 3 | Personality | Multi-select: Minimalist, Foodie, Sentimental, Practical, Luxury | `&interests=foodie,luxury` |
| Step 4 | Budget Band | Under ₹500, ₹500–₹1,500, ₹1,500–₹3,500, ₹3,500+ | `&min_price=500&max_price=1500` |
| Step 5 | Urgency | Tomorrow (1d), Within 3 Days (3d), Flexible (NULL) | `&urgency_days=1` |

Every matched card renders a dynamic `"Why this fits"` chip derived from the query response alongside real-time URL state preservation.

## Step 3: Faceted Catalog & Collection Pages (/shop, /collections/:slug)

The discovery catalog maintains high browsing velocity across desktop sidebars and responsive mobile bottom-sheets.

### Facet Filtering Architecture

- **Horizontal Quick Pills:** Sticky sub-navigation displaying active filters: `Under ₹500`, `Personalizable`, `Tomorrow Delivery`, and `Top Rated (4.5+)`.
- **Pre-Flight Filter Counts:** Facet pickers calculate and show available matching items prior to application (e.g., `Personalizable (42)`).
- **State Synchronization:** Filter states serialize into canonical URL queries (`/shop?filter_personalizable=true&sort=curated`), allowing full deep-linking support across sessions.

### Editorial Product Card Specifications

- **Visual Canvas:** Fixed `aspect-[4/5]` layout using Next.js Image optimization (`sizes="(max-width: 768px) 50vw, 25vw"`).
- **Hover Interaction:** On desktop hover or mobile touch-swipe, the lifestyle photo transitions to the secondary presentation image showing the unboxed product in its presentation gift box.
- **Badge Constraints:** Strictly limited to a maximum of one pill badge per card: priority is given to `Personalizable`, followed by `Tomorrow Delivery`.
- **Stock & Price Presentation:** Displays INR pricing (`Intl.NumberFormat('en-IN')`) with strikethrough compare-at rates where applicable. Fake counters (e.g., "Only 2 left!") are strictly prohibited. Optimistic mutation heart icons provide instant wishlist saves.

## Step 4: Research-Backed Product Detail Page (/products/:slug)

The PDP handles configuration, packaging transparency, fulfillment calculation, and personalization data assembly.

```
┌───────────────────────────────────────┬───────────────────────────────────────┐
│              MEDIA GALLERY            │          COMMERCIAL SUMMARY           │
│  ┌─────────────────────────────────┐  │  • Title & Verified Reviews           │
│  │ Touch Scroll-Snap Gallery       │  │  • "Available · Ready to Craft & Ship"│
│  │ (Zoom Lightbox / Showcase MP4)  │  │  • Live Pincode Estimator & Cutoff    │
│  └─────────────────────────────────┘  ├───────────────────────────────────────┤
│  ┌─────────────────────────────────┐  │        PERSONALIZATION STUDIO         │
│  │ Slide N: "How It Arrives"       │  │  • Recipient Name & Real-time Canvas  │
│  │ (Box, Ribbon, Protective Pack)  │  │  • Occasion-based Note Inspiration    │
│  └─────────────────────────────────┘  │  • Photo Cropper (Edge Validated)     │
│                                       │  • Gift Wrap / QR Greeting Add-ons    │
└───────────────────────────────────────┴───────────────────────────────────────┘
```

---

### 1. Media Presentation & "How It Arrives"

Galleries utilize CSS scroll-snap with pinch-to-zoom overlays. Where configured in `products.showcase_video_url`, an inline muted MP4 loop plays automatically. A designated packaging slide visually sets customer expectations by detailing the rigid keepsake box, protective buffer, ribbons, and accompanying documentation.

### 2. Commercial Tier & Availability Policy

Items render the explicit availability indicator:

- **Default Policy:** `is_available = true` and `track_inventory = false` renders a green affirmative badge: `"Available · Ready to Craft & Ship"`.
- **Tracked Stock:** If and only if `track_inventory = true`, the system evaluates variant inventory levels and displays standard stock limits without synthetic scarcity manipulation.
- **Pricing & Thresholds:** Highlights total base price alongside dynamic progress bars tracking free-shipping qualification (e.g., *"Add ₹249 more for Free Shipping"*).

### 3. Pincode Fulfillment Engine

An asynchronous query assesses Indian postal codes against courier APIs and internal workshop lead times. Upon resolution, it surfaces deterministic transit dates coupled with a countdown timer (e.g., *"Order within 3 hrs 14 mins for delivery by Thursday, Oct 24"*).

### 4. Inline Personalization Studio

Driven directly by `products.personalization_schema`:

- **Text Engraving:** Inputs for recipient names or monogram characters featuring live character counters and real-time SVG/Canvas text-layer previews.
- **Gift Note Console:** An expandable note field equipped with context-aware inspiration chips (`Birthday`, `Anniversary`, `Cheer Up`) that insert structured starting copy.
- **Secure Asset Upload:** Native camera and photo library triggers with client-side canvas cropping (1:1 / 4:5 ratios). Assets pass file-size/resolution validation before streaming to the private Supabase bucket `personalization-uploads`. Secure signed URLs are retained in the cart session state.
- **Gifting Add-on Pipeline:** Selection modules tied to the `gift_addons` database table. QR Audio/Video greetings present explicit user assurances: *"Add QR Video/Audio now — record right after checkout with zero rush."*

### 5. Technical Specifications & Conversational Assistance

- **Structural Details:** Accordions expose raw material origin, exact dimensions (mm/cm), shipping metrics, and specialized care guidelines.
- **Direct Escalation:** A contextual trigger (*"Need bulk quantities or special customization? Ask our team"*) opens the Phase 5E Concierge Support Chat, pre-injecting `context_product_id` and variant configurations into the message thread.

### 6. Mobile Sticky Action Bar

A fixed viewport footer styled with safe-area bottom padding. It tracks the calculated total—combining variant modifications, engraving fees, and selected add-ons—alongside a prominent `"Add Gift to Bag"` action button.

## Step 5: Build Your Own Hamper Studio (/hampers/build)

A guided workflow that allows users to create bespoke gift boxes, backed by `hamper_templates` and `products.is_hamper_eligible = true`.

```
STEP 1: Box Selection ──► STEP 2: Curation Engine ──► STEP 3: Finishing Touches
(Dimensions & Base)       (3–5 Live Item Slots)        (Ribbons, Cards & QR)
```

---

### Hamper Builder Workflow

- **Step 1: Select Keepsake Box:** Users choose their container base (e.g., Matte Noir Box, Rustic Wooden Trunk, Pastel Botanical Box). This defines maximum slot capacity (3 to 5 items), packaging dimensions, and base container pricing.
- **Step 2: Curation Engine (Live Slot Manager):**
  - Displays a visual status bar indicating current capacity (e.g., `3 of 5 slots filled`).
  - Catalog lists items flagged with `is_hamper_eligible = true`.
  - Dynamic business logic applies incremental tier discounts (e.g., 3 items = 5% off, 4 items = 10% off, 5 items = 15% bundle discount) computed on the fly.
- **Step 3: Finishing Touches & Cart Consolidation:**
  - Selection of silk ribbon color palettes.
  - Inclusion of greeting card themes and physical or QR video message formats.
  - Payloads map into a consolidated cart item with custom line items:

```json
{
  "item_type": "custom_hamper",
  "hamper_template_id": "8c7d3d2e-5f1b-4f9e-9d22-11a52b34a981",
  "box_name": "Artisanal Wooden Keepsake Chest",
  "base_price": 650.00,
  "slot_items": [
    { "product_id": "a1b2c3d4-0001", "variant_id": "v1", "price": 450.00 },
    { "product_id": "a1b2c3d4-0002", "variant_id": "v2", "price": 890.00 },
    { "product_id": "a1b2c3d4-0003", "variant_id": "v3", "price": 320.00 }
  ],
  "finishing_touches": {
    "ribbon_color": "Eucalyptus Green",
    "card_id": "card_gold_foil_01",
    "personal_note": "Happy Housewarming, Aditi! Wishing you endless warmth.",
    "qr_video_enabled": true
  },
  "bundle_discount_applied": 0.05,
  "final_calculated_price": 2204.00
}
```

---

## Technical Specifications: Database Schemas & Storage

### DDL Definitions

```sql
-- Hamper Templates Definition
CREATE TABLE hamper_templates (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  name VARCHAR(255) NOT NULL,
  slug VARCHAR(255) UNIQUE NOT NULL,
  description TEXT,
  min_items INT NOT NULL DEFAULT 3,
  max_items INT NOT NULL DEFAULT 5,
  base_price NUMERIC(10,2) NOT NULL DEFAULT 0.00,
  dimensions_spec JSONB,
  image_url TEXT NOT NULL,
  is_active BOOLEAN NOT NULL DEFAULT TRUE,
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- Gift Add-ons Specification
CREATE TABLE gift_addons (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  type VARCHAR(50) NOT NULL, -- 'wrap', 'card', 'qr_video', 'keepsake_charm'
  title VARCHAR(255) NOT NULL,
  price NUMERIC(10,2) NOT NULL DEFAULT 0.00,
  preview_thumbnail_url TEXT,
  configuration_schema JSONB DEFAULT '{}'::jsonb,
  is_active BOOLEAN NOT NULL DEFAULT TRUE
);

-- Product Personalization Schema Extension
ALTER TABLE products 
ADD COLUMN IF NOT EXISTS is_hamper_eligible BOOLEAN NOT NULL DEFAULT FALSE,
ADD COLUMN IF NOT EXISTS showcase_video_url TEXT,
ADD COLUMN IF NOT EXISTS lead_time_days INT NOT NULL DEFAULT 2,
ADD COLUMN IF NOT EXISTS personalization_schema JSONB DEFAULT '{
  "enabled": false,
  "supports_text": false,
  "max_text_characters": 0,
  "supports_photo": false,
  "photo_aspect_ratio": "1:1",
  "min_resolution_dpi": 300
}'::jsonb;
```

---

### Storage Security Policies

```sql
-- Private Personalization Uploads Bucket Setup
INSERT INTO storage.buckets (id, name, public) 
VALUES ('personalization-uploads', 'personalization-uploads', false)
ON CONFLICT (id) DO NOTHING;

CREATE POLICY "Allow Authenticated and Guest Uploads"
ON storage.objects FOR INSERT 
TO public
WITH CHECK (bucket_id = 'personalization-uploads');

CREATE POLICY "Allow Internal Owner Read Access"
ON storage.objects FOR SELECT
TO authenticated
USING (bucket_id = 'personalization-uploads');
```

---

## Phase 3 Definition of Done (Gate Requirements)

Every acceptance criteria item below must be satisfied prior to marking Phase 3 complete:

```json
[ ] Verification 1: Supabase Live Integration
    Homepage, Gift Finder, Catalog, PDP, and Hamper Builder instantiate 
    state entirely via live Supabase queries and RPCs (zero static dummy arrays).

[ ] Verification 2: Always-Available Stock Policy Enforcement
    Products with track_inventory = false display "Available · Ready to Craft & Ship". 
    No artificial stock counts or backorder warnings are surfaced anywhere.

[ ] Verification 3: Secure Asset Storage & Transformation
    Customer personalization photos upload to the private personalization-uploads bucket. 
    Image cropper enforces aspect ratios; PDP displays signed access URLs.

[ ] Verification 4: Packaging & Add-On Transparency
    PDP gallery contains the "How It Arrives" gift packaging slide. 
    Add-on selections update the running total with the post-purchase video recording notice.

[ ] Verification 5: Live Pincode Estimator & Cutoff Clock
    Validating a delivery pincode surfaces the estimated delivery date 
    alongside a real-time countdown clock tracking dispatch deadlines.

[ ] Verification 6: Deep-Link Parameter Synchronization
    All filter actions across /shop and choices across /gift-finder persist 
    consistently into URL search parameters for link sharing and browser reloads.
```

---
