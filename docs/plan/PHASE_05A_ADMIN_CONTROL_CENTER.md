# PHASE 5A: DEDICATED ADMIN OPERATIONS & FULFILMENT CONTROL CENTER

Technical Architecture, Operational Workflows & Implementation Specification for Physical Gifting Fulfilment

Prerequisite: Phases 1–4 approved. Reference: `00_MASTER_CONTEXT.md`.

## 1. System Objective & Design Philosophy

Build an independent, code-split operational Admin Single-Page Application (`/admin/*`) engineered explicitly for physical workshop packing lines, personalization review, high-throughput dynamic QR card batching, zero-friction catalog toggling, and auditable financial operations.

- **Independent Lifecycle:** Total decoupling from the storefront runtime. The customer bundle retains zero admin code or dependencies.
- **Operational Ergonomics:** Optimized for physical gifting assembly stations, packing desks, and triage operators working under strict same-day dispatch cutoffs.
- **Defensive Security & Compliance:** Multi-layered RBAC enforced at client routing, API edge boundaries, and database Row-Level Security (RLS), with zero mutable actions bypassing immutable audit logging.

## 2. Step 1: Isolated Admin Shell & RBAC Governance

### 2.1 Workspace Architecture & Performance Isolation

- **Bundle Splitting:** Dynamic route chunking configured in Vite/Next. Storefront initial JavaScript payload contains no operational dashboard modules, internal schemas, or administrative packages.
- **High-Density Industrial UI:** Built on a cool neutral slate visual system (`#F8FAFC` canvas, `#0F172A` deep typography, `#E2E8F0` structural boundaries) utilizing maximized viewports, sticky table headers, collapsible sidebar rails, and responsive triage layouts for handheld warehouse scanning devices.
- **Instant Keyboard Navigation:** Global `Cmd+K` / `Ctrl+K` command palette enabling zero-latency cross-indexing across:
  - Order Number (`#ORD-XXXXX`)
  - Recipient or Buyer Phone Number
  - Product SKU / Barcode
  - Logistics Tracking Number (AWB)
  - Support Ticket Reference

### 2.2 Role-Based Access Control (RBAC) Matrix

Enforced bidirectionally through frontend route guards and backend PostgreSQL RLS leveraging `auth.uid()` and an optimized `is_admin()` security definer function:

| Role Identifier | Operational Scope | Permitted Capabilities & Views | Restricted Actions |
| --- | --- | --- | --- |
| `super_admin` | Global Infrastructure & Operations | Complete read/write access across all administrative modules, financial refunds, and system configuration. | None. Full platform governance. |
| `operations` | Workshop Assembly & Fulfilment | Orders Queue, Personalization Proofs, QR Generation, AWB Creation, Shipping Dispatches, NDR management. | Financial refunds above standard thresholds, coupon generation, catalog price changes. |
| `catalog_manager` | Merchandising & Discovery | Catalog CRUD, Simple Availability switches, Tag weights, Collection curations, Hamper template configurations. | Order triage modifications, customer PII unmasking, payment adjustments. |
| `support` | Customer Success & Resolution | Order status tracking, claim link resends, review moderation, customer CRM, ticket triage. | Bulk catalog deletions, core store operational blackouts, manual inventory overrides. |

### 2.3 Immutable Mutation Auditing (`admin_activity_logs`)

Every administrative mutation (`INSERT`, `UPDATE`, `DELETE`) appends an immutable JSON record to the audit table:

- **Session Context:** Administrative User ID, Role, Client IP Address, User Agent.
- **Entity Target:** Target Table Name, Target Record UUID, Operation Type.
- **Delta Payload:** Full snapshot diff (`before_state` vs. `after_state`) in indexed `jsonb`.
- **Execution Boundary:** Automatically committed within the transaction block. Disallowed from administrative updates or deletions.

## 3. Step 2: Operational Command Dashboard (`/admin`)

Designed to prioritize urgent physical packing desk SLAs and operational bottlenecks rather than passive analytics.

### 3.1 Real-Time Action & SLA Triage Cards

- **Same-Day Dispatch Cutoff Timer:** Dynamic countdown timer pegged to daily courier handoff schedules (e.g., 14:00 and 18:00 runs), flagging outstanding orders requiring packaging within 60 minutes.
- **Pending Personalization Proofs:** Real-time count of customer-customized items requiring manual studio review before entering production.
- **Unclaimed Addressless Gifts:** Active count of gifts awaiting recipient address input approaching the 48-hour auto-reminder or 7-day expiration boundary.
- **Pending Support Escalations:** Live queue of unresolved customer delivery queries, address correction requests, or packaging alterations.

### 3.2 Core Financial & Operational Metrics

- **Financial Performance:** Daily Gross Revenue, Net Revenue (post-discounts and refunds), Average Order Value (AOV), and Real-Time Blended Margin.
- **Conversion & Recovery:** Abandoned Cart Recovery conversions, voucher redemption rates, and checkout abandonment velocity.
- **Longitudinal Trends:** Contextual multi-timeframe analytics (7-day, 30-day, and 90-day intervals) evaluating order volume curves and revenue runs.
- **Merchandising Attribution:** Top-performing products, trending gifting occasions, and conversion rates driven by the interactive Gift Finder studio.

## 4. Step 3: Order, Personalization Proof & QR Print Queue (`/admin/orders`)

Dedicated operational queue matching physical workflow stages inside the gifting assembly center.

### 4.1 Tab 1: Awaiting Recipient Claim

- **Pipeline Monitoring:** Dedicated tracking interface for addressless gifting orders awaiting recipient input.
- **Direct Actions:** Single-click resend of SMS/WhatsApp/Email claim notifications to recipient; copy direct claim token URL (`/claim/:token`).
- **Claim Lifecycle Controls:** Manual address entry overrides for phone-in support, automated reminder triggers, and expired-claim resolution (refund vs. customer credit issuance).

### 4.2 Tab 2: Personalization Proof Queue

- **Split-Screen Studio Interface:**
  - Left pane: Customer specifications (recipient name, custom engraving text, greeting message, font selection).
  - Right pane: High-resolution signed image download viewer with pan/zoom verification for uploaded customer photographs.
- **Action Routing:**
  - `Approved`: Automatically stamps proof metadata, transitions line item status to `Ready to Pack`, and unblocks queue processing.
  - `Needs Revision`: Prompts structured rejection modal (e.g., "Blurry upload", "Unsupported aspect ratio", "Text overflow"). Automatically triggers customer notification requesting re-upload via dynamic upload link.

### 4.3 Tab 3: Ready to Pack & Print Line

- **Price-Hidden Gift Packing Slip:** Single-click, thermal/laser-ready A4/A5 packing slip honoring `hide_price_on_invoice = true`. Emphasizes recipient details, custom box assembly instructions, included hamper components, and internal QA checklist.
- **Dynamic QR Greeting Card Sheet:** Automated generator creating high-resolution vector/PNG sheets featuring customer notes and dynamic QR codes pointing to `/unwrap/:token`. Supports batch card-stock printing profiles.
- **Logistics Automation:** Single-click integration with Shiprocket API:
  - Generate package dimensions/weights automatically based on variant metadata.
  - Direct generation and assignment of AWB (Air Waybill).
  - Batch dispatch status advancement from `Ready to Pack` to `Dispatched`.

### 4.4 Tab 4: Dispatched, NDR, Delivered, Returns & Refunds

- **Audit Trail Tracking:** Comprehensive `order_status_history` interactive timeline recording status transitions, tracking numbers, and courier handoffs.
- **NDR Triage Station:** Non-Delivery Report management for failed courier attempts; enables rapid recipient contact, landmark capture, and re-attempt dispatch instructions.
- **Inspection & Return Protocol:** Workshop return inspection interface to log physical receipt condition (damaged in transit, intact, opened seals).
- **Server-Side Financial Refunds:** Secure trigger for `process-razorpay-refund` Edge Function:
  - Supports complete or line-item partial refunds.
  - Requires mandatory operational reason tagging.
  - Appends immutable entries to `refunds` ledger while reconciling original gateway transaction IDs.

## 5. Step 4: Catalog, Availability Controls & Merchandising (`/admin/catalog`, `/admin/merchandising`)

### 5.1 Product & Variant Studio

- **Comprehensive Entity CRUD:** Deep management interface for parent products, variants, SKUs, physical package weights, dimensions, and tier-based pricing.
- **Visual Personalization Schema Builder:** Drag-and-drop schema designer defining field constraints (character limits, supported file types, preview rendering zones) exposed to customers during checkout.
- **Packaging Configuration:** Define compatible outer boxes, fill types, and satin ribbon combinations linked to product variant weights.

### 5.2 Zero-Friction Availability System

```
                  +-----------------------------------+
                  |      Product / Variant Entity     |
                  +-----------------------------------+
                                    |
                    [ Is "track_inventory" enabled? ]
                                    |
                    +---------------+---------------+
                    |                               |
                 (NO)                             (YES)
                    |                               |
       [ Default Operational Mode ]      [ Capped Seasonal Drop ]
                    |                               |
        Toggle "is_available"             Evaluate "stock_quantity"
        (Active / Paused)                 against incoming orders
                    |                               |
        1-Click Immediate Effect          Auto-depletes until zero
```

---

- **Default Mode (**`track_inventory = false`**):** Products default to always-available. Workshop staff rely on a prominent, 1-click `Available / Paused` toggle (`is_available`). Eliminates the daily overhead of reconciling inventory counts for made-to-order gift hampers.
- **Seasonal Drop Mode (**`track_inventory = true`**):** Collapsible configuration revealed exclusively for limited-run artisan boxes or capped seasonal batches. Tracks physical stock decrements upon confirmed order capture.

### 5.3 Discovery & Gift Finder Studio

- **Taxonomy Engine:** Manage global `gift_tags` (e.g., "For Him", "Anniversary", "Under ₹2000", "Corporate") and curate occasion hierarchies.
- **Relevance Weight Tuning:** Adjust scoring matrix via `product_gift_tags.relevance_weight` (range 1–100) to fine-tune recommendation algorithms in customer-facing discovery flows.
- **Collection Merchandising:** Drag-and-drop sort orders for storefront collection displays with scheduled launch and retirement time windows.
- **Hamper Template Engine:** Define multi-product bundling rules, required box foundations, and dynamic bundle discounts.

## 6. Step 5: Customers, Marketing, Store Settings & Play Admin

### 6.1 Customer CRM & Gifting Profiles

- **Customer LTV Metrics:** Aggregated metrics for total spend, order cadence, and average basket composition.
- **Interactive Gifting History:** Chronological timeline separating orders placed for self versus gifts dispatched to distinct recipients.
- **Gifting Reminders & Calendars:** Visibility into stored recipient anniversaries, birthdays, and calendar triggers.
- **Loyalty Adjustments:** Super-admin and operations interface to manually adjust loyalty credits with mandatory auditing and justification logs.

### 6.2 Review Moderation

- **Verification Logic:** Visual confirmation pipeline verifying customer reviews against original `order_item_id` records, programmatically applying the "Verified Buyer" badge.
- **Media Inspection:** Review and approve customer-submitted unboxing photos and video clips before public CDN distribution.
- **Reputation Controls:** Single-click approval, rejection, or escalation of customer feedback.

### 6.3 Coupons & Promotions Studio

- **Rule-Based Engine:** Create coupons based on Percentage, Flat Amount, or Free Shipping thresholds.
- **Usage Constraints:** Configurable minimum order values, expiration dates, total usage caps, and single-use-per-user limits.
- **Performance Analytics:** Real-time visibility into coupon redemption velocity, total discount spend, and margin impact.

### 6.4 Store Operations & Play Administration

- **Storefront Public Settings:** Free-shipping order thresholds, physical order cutoff schedules, and holiday delivery blackout dates.
- **Private Operational Settings:** FinOps controls (monthly AI spend caps, API usage monitors), operational Telegram alert webhooks, and the internal customer support FAQ knowledge base.
- **Play Administration:** Comprehensive management interfaces for interactive storefront entities, preserved gamified campaign components, and unwrap engagement triggers.

## 7. Phase 5A Definition of Done (Gate Requirements)

Every acceptance requirement must be verified across test environments before deploying the Phase 5A control plane to production:

```
[ ] 1. Bundle Isolation
    Production build analysis demonstrates that the storefront entry point 
    contains 0kB of admin routing or management components.

[ ] 2. Cryptographic & Database RBAC
    Direct HTTP/REST requests to administrative RPCs or tables from non-admin 
    authenticated tokens are rejected with a 403 Forbidden status via PostgreSQL RLS.

[ ] 3. End-to-End Fulfilment Verification
    Workshop staff can accept an order, approve the personalization proof, download 
    the full-resolution photo, generate dynamic QR codes and packing slips, dispatch 
    the package via Shiprocket, and process an auditable refund.

[ ] 4. Zero-Friction Availability Verification
    Toggling a product to "Paused" instantly disables public storefront purchasing 
    without requiring manual inventory count reconciliations (track_inventory = false).

[ ] 5. Immutable Mutation Audit Completeness
    Every Administrative INSERT, UPDATE, or DELETE operation results in a verified, 
    un-bypassable entry in the admin_activity_logs table.
```

---
