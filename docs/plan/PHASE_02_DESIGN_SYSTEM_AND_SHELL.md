# PHASE 2: DESIGN SYSTEM, MOBILE-FIRST iOS SAFARI SHELL & NAVIGATION

Engineering Architecture & Implementation Plan · Prerequisite: Phase 1 Approved · References: 00_MASTER_CONTEXT.md

## 1. Executive Summary & Core Objective

Phase 2 engineers the front-facing core of Giftology 2.0. The primary focus is building an editorial design system, establishing a modular domain folder structure with zero raw database calls in UI components, implementing iOS Safari-hardened mobile layout primitives, and delivering an intent-first navigation system featuring a live SLA delivery strip and zero-dead-end PostgreSQL-backed search.

## 2. Modular Frontend Architecture

The codebase enforces a unidirectional dependency structure. Direct database access via `supabase.from(...)` is prohibited inside components; all queries and mutations flow through typed repository services and Edge Function client layers.

### Directory Mapping & Responsibilities

| Directory Path | Architectural Scope | Key Exports & Concrete Responsibilities |
| --- | --- | --- |
| `src/app/` | Core App Shell | Providers (`QueryClientProvider`, `AuthProvider`, `PincodeProvider`, `CartDrawerProvider`, `SupportDrawerProvider`, `ToastProvider`), split lazy storefront vs. admin routers. |
| `src/design-system/` | Shared Foundations | Design tokens, typography definitions, accessible primitives (`Button`, `BottomSheet`, `Drawer`, `Modal`, `Input`, `QuantityStepper`, `Skeleton`). |
| `src/services/` | Typed Data Layer | Typed Supabase database repositories, auth sessions, and Edge Function wrapper clients. |
| `src/features/home/` | Editorial Storefront | Intent-driven editorial homepage, dynamic collection banners, lookbook sections. |
| `src/features/gift-finder/` | Conversational Discovery | 5-step interactive recommendation funnel, quiz state management, rule-based matching. |
| `src/features/catalog/` | Product Experience | Category lookbooks, multi-faceted filtering, catalog grids, Product Detail Pages (PDP), verified review threads. |
| `src/features/personalization/` | Customization Engine | Name engraving, note composer, photo uploader with client preview, wrap, premium greeting card, and QR digital reveal selector. |
| `src/features/hampers/` | BYOH Studio | "Build Your Own Hamper" 3D/canvas multi-step box builder, tray constraints, live price tally. |
| `src/features/cart-checkout/` | Transaction Flow | Slide-over cart bag, guest-to-user cart persistence, 3-step gifting-optimized checkout, Razorpay SDK integration. |
| `src/features/unwrap/` | Recipient Experience | Recipient dynamic landing view (`/unwrap/:token`), animated digital reveal sequence, thank-you note trigger. |
| `src/features/claims/` | Addressless Gifting | WhatsApp link recipient fulfillment portal (`/claim/:token`), address capture, dispatch notification consent. |
| `src/features/support/` | Customer Concierge | Floating support launcher, realtime WebSocket-connected support drawer, proactive order assistance. |
| `src/features/account/` | User Hub | Profile management, address book, saved wishlists, historical orders, loyalty rewards, Gifting Calendar reminders. |
| `src/features/play/` | Interactive Loyalty | Branded gamified experience built on top of preserved Play tables and daily check-in mechanics. |
| `src/features/admin/` | Backoffice (Isolated) | Lazy-loaded administrative workspace, Auto-Lister intake, real-time Agent Bar, and unified Support Inbox. |
| `src/lib/` | Cross-Cutting Utils | `Intl.NumberFormat` INR currency formatters, pincode SLA calculators, iOS viewport coordinate hooks, JSON-LD schemas. |

## 3. Visual Identity: Editorial Warmth & Modern Craft

Giftology 2.0 shifts away from homogenized SaaS-style e-commerce cards. Visuals are grounded in warm physical textures, editorial framing, and high-contrast typography.

### Design Tokens & CSS Custom Properties

```css
:root {
  /* Surface & Canvas System */
  --bg-canvas: #FAF8F5;          /* Warm Alabaster base page canvas */
  --bg-surface: #FFFFFF;         /* Crisp Paper White cards, sheets, elevated layers */
  --bg-subtle: #F2ECE4;          /* Warm Linen secondary blocks & inset trays */

  /* Ink & Typography Palette */
  --ink-primary: #191817;        /* Deep Charcoal Ink for titles, body, primary contrast */
  --ink-muted: #645F5A;          /* Warm Stone for metadata, captions, secondary specs */

  /* Distinctive Brand Accents */
  --accent-brand: #B45B3E;       /* Burnished Terracotta for primary actions & celebratory nodes */
  --accent-trust: #214E3E;       /* Deep Pine for verified reviews & delivery certainty tags */

  /* Borders & Separation */
  --border-hairline: #E8E2D9;    /* 1px Warm Sand border dividers */
}
```

---

### Typography System

- **Display & Editorial Headlines:** `Fraunces` (variable, softly softened optical sizing) or `Cormorant Garamond` used across collection headers, curated story features, and real-time custom greeting card previews.
- **Functional UI & Metadata:** `Plus Jakarta Sans` applied to all navigational UI, filters, specifications, and button labels.
- **Financial & SLA Data:** Strict application of `font-variant-numeric: tabular-nums` across all Indian Rupee displays (e.g., ₹499, ₹2,499), SLA countdown timers, and dates to ensure visual alignment during live updates.

### Imagery & Motion Language

- **Editorial Ratio:** All product and curated lookbook imagery enforces an `aspect-[4/5]` portrait container with subtle warm edge fading.
- **Accessible Motion:** All micro-interactions (cart drawer slides, accordion expansions, hover states) leverage restrained `cubic-bezier(0.16, 1, 0.3, 1)` transitions. Transitions are completely disabled or reduced to instant fades under `@media (prefers-reduced-motion: reduce)`.

## 4. Mobile-First & iOS Safari Engineering Primitives

iOS Safari introduces complex viewport resizing, bouncing gestures, and keyboard overlays. The mobile shell implements targeted low-level workarounds:

- **Viewport Configuration:** Set `viewport-fit=cover` directly inside `index.html` to leverage edge-to-edge rendering around the Dynamic Island and bottom indicator.
- **Dynamic Height Bounds:** Use `min-h-[100dvh]` and `h-[100dvh]` with `@supports (-webkit-touch-callout: none)` fallbacks to `100svh`. This prevents iOS Safari's auto-collapsing address bar from clipping action buttons, bottom sheets, the Gift Finder wizard, and the Support Drawer.
- **Notch & Home Indicator Insets:** Standardize padding across all sticky components:
  - Top navigation: `padding-top: max(12px, env(safe-area-inset-top))`
  - Bottom floating bar and sticky checkout footers: `padding-bottom: max(12px, env(safe-area-inset-bottom))`
- **Keyboard Inset Hook (**`useVisualViewport`**):** Listen to `window.visualViewport` resize and scroll events to dynamically offset pinned inputs (Support chat composer, checkout note forms) above the on-screen software keyboard.
- **Auto-Zoom Prevention:** Enforce a minimum base font size of `16px` on all text inputs, textareas, and selects. Enforce `inputMode="numeric"` with matching `autoComplete` tags on pincode and telephone fields.
- **Touch Primitives:** Strict enforcement of `44x44px` minimum interactive hit targets. Carousels utilize CSS scroll-snap points (`scroll-snap-type: x mandatory`). Bottom sheets implement interactive touch drag handles with zero-leak body scroll locking (`overflow: hidden; touch-action: none; position: fixed; width: 100%`).

## 5. Navigation Architecture, Pincode Context & Search

### Live Pincode & SLA Delivery Engine

The global pincode context validates against service zones, persisting results across sessions:

- **Persistence Strategy:** Local storage key `giftology_pincode_context` mirrored to Supabase `profiles.default_shipping_pincode` upon customer authentication.
- **Context State:**
  - Active Pincode: 6-digit numeric string (e.g., `400063`).
  - SLA Tier: Same-Day, Next-Day, or Standard Express (2–4 days).
  - Cutoff Ticking Timer: Live countdown calculating time remaining until the next warehouse dispatch batch (e.g., *"Order within 2h 14m for Tomorrow Delivery"*).
- **Modal Trigger:** One-tap pill in the persistent header opens a clean numeric entry sheet with automatic geocoding detection.

### Desktop Navigation Structure

Single consolidated navigation bar operating above an editorial backdrop:

- **Find a Gift:** 4-column mega-drawer categorizing paths:
  1. *By Recipient* (Him, Her, Couples, Parents, Corporate, Teens)
  2. *By Occasion* (Anniversary, Birthday, Housewarming, Wedding, Express Apology)
  3. *By Budget* (Under ₹999, ₹1,000–₹2,499, ₹2,500–₹4,999, Luxury Keepsakes ₹5,000+)
  4. *By Interest & Vibe* (Gourmet Epicurean, Desk Sanctuary, Wellness & Self-Care, Keepsakes)
- **Collections:** Curated Ready-Made Hampers, Build a Hamper Studio, Limited Holiday Drops, Same-Day Dispatch, Luxury Box Sets.
- **Personalize:** Engraved Keepsakes, Photo-Embedded Memory Boxes, Custom QR Greeting Cards.
- **Play:** The Giftology Play interactive rewards lounge.
- **Utility Cluster:** Intent Search trigger, Pincode selector, Wishlist badge count, Account menu, Cart Drawer toggle with live badge count.

### Mobile Shell & 5-Tab Navigation

- **Sticky Top Utility Bar:** Wordmark logo, compressed live delivery status indicator (e.g., `Deliver to: 400063`), and a full-width search input trigger.
- **Pinned 5-Tab Safe-Area Navigation:**
  1. *Home* (Storefront editorial feed)
  2. *Browse* (Faceted category and occasion directory)
  3. *Gift Finder* (Elevated terracotta center trigger launching the 5-step interactive engine)
  4. *Wishlist* (Saved items with real-time stock and price change notifications)
  5. *Bag* (Cart drawer toggle displaying real-time item count indicator)

### Zero-Dead-End PostgreSQL Intent Search Engine

The search system is backed by PostgreSQL text search capabilities:

- **Query Pipeline:** Text inputs are normalized and queried against generated `search_vector` columns (incorporating product titles, descriptions, categories, and tags) combined with `pg_trgm` fuzzy similarity indexes (similarity threshold set at `0.3` to gracefully absorb customer spelling mistakes).
- **Budget Phrase Extraction:** Regular expressions intercept colloquial budget constraints from raw strings (e.g., "gifts under 1000", "presents below 2500") and automatically convert them into relational price filters (`price <= 100000`).
- **Instant Typeahead Groups:**
  - *Intents & Occasions:* Direct links to curated filter states (e.g., "Birthday gifts for coworkers").
  - *Curated Collections:* Thematic groupings matching keywords.
  - *Direct Products:* Compact previews featuring thumbnail, title, tabular-formatted INR price, and guaranteed delivery tag.
- **Zero-Result Recovery Protocol:** When no direct matches exist, the UI suppresses standard "No items found" states:
  - Resolves closest fuzzy word alternatives ("Did you mean *Gourmet Hamper*?").
  - Serves top 4 trending gifts nationwide.
  - Displays a prominent CTA: *"Launch Gift Finder with these clues"*, pre-populating the 5-step engine with the user's unfulfilled search terms.

## 6. Phase 2 Definition of Done (Gate Requirements)

To transition to Phase 3, all criteria below must be validated across modern desktop browsers and physical iOS Safari devices:

- [ ] Design tokens, typography variables, and accessible components (BottomSheet, Drawer, QuantityStepper, useVisualViewport) tested.

- [ ] Desktop 4-column mega-drawer and mobile safe-area 5-tab navigation operational.

- [ ] Pincode system persists to local storage/profile and updates delivery SLA countdown timers.

- [ ] PostgreSQL search_vector and pg_trgm search handles typos, budget extraction, and zero-dead-end fallback states.

- [ ] Layout primitives verified on physical iOS devices: zero keyboard clipping, zero horizontal overflow, and safe-area insets respected.

---
