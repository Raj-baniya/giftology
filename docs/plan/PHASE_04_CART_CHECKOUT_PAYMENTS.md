# PHASE 4: CART, GIFTING CHECKOUT, RAZORPAY, QR UNWRAP & CUSTOMER HUB

Technical Specification & Architecture Blueprint for the Transactional Commerce Layer.

Prerequisite: Phases 1–3 approved. Reference architectural context in `00_MASTER_CONTEXT.md`.

## Objective

Build the complete transactional commerce layer: persistent guest/authenticated cart synchronization, a guest-first collapsible gifting checkout flow (including addressless WhatsApp link gifting), Always-Available-aware transactional order creation, hardened multi-layer Razorpay verification, QR Digital Unwrap experience, and the post-purchase Customer Account & Giftology Play hub.

## Architectural Component Overview

| Layer | Primary Responsibilities | Data Entities / APIs |
| --- | --- | --- |
| Cart & Drawer | Guest session persistence, auth migration, live threshold metrics | `carts`, `cart_items`, `validate_coupon` RPC |
| Checkout Flow | 3-step accordion, addressless handling, SLA date routing | `/checkout`, `/claim/:token`, Google Maps Places API |
| Backend Core | ACID order reservation, stock decoupling, Razorpay bridge | `create_order_with_reservation`, `create-razorpay-order` |
| Verification | Webhook idempotency, HMAC check, lookup API validation | `verify-razorpay-payment`, `payment_webhook_events` |
| Post-Purchase | Zero-login media unwrap, dynamic claim portal, account hub | `/unwrap/:token`, `gift_unwrap_cards`, `loyalty_transactions` |

## Step 1: Persistent Cart & Slide-Over Bag Drawer

### 1.1 State Synchronization & Session Migration

- Client carts instantiate with a cryptographically secure UUID (`guest_token`) stored in persistent browser storage (`localStorage` + HTTP-only fallback cookie).
- Database entries in `carts` link to `guest_token` where `user_id IS NULL`.
- Upon authentication (login or sign-up), an atomic migration trigger executes:
  - Merges items from `carts WHERE guest_token = :token` into `carts WHERE user_id = :auth_id`.
  - If identical variant IDs exist, quantities aggregate up to variant max limit.
  - Cleans up orphaned guest cart records and retains the consolidated `cart_id`.

### 1.2 Slide-Over Bag Drawer Components

- **Dynamic Shipping Meter:** Real-time progress bar computing remaining cart value against free-shipping threshold (e.g., `threshold - current_subtotal`).
- **Accessible Quantity Control:** Accessible `-` and `+` `QuantityStepper` controls supporting keyboard navigation, screen reader accessibility, and micro-debounced updates.
- **Inline Personalization Engine:**
  - Real-time preview snippet per item (configured text, monogram strings, uploaded image thumbnails).
  - Direct 1-tap "Edit Personalization" modal trigger without leaving the bag drawer.
- **Order-Level Gifting Add-Ons:**
  - Master toggle: *"Make this a gift — hide prices & add gift note"*.
  - Carousel for curated wrapping papers, customized greeting cards, and QR video add-ons.
- **Client-Side Real-Time Validation:** Input field calling `validate_coupon` RPC immediately reflecting discount values and eligibility criteria.

## Step 2: Guest-First 3-Step Collapsible Checkout (`/checkout`)

### 2.1 Checkout Architecture & Step State Machine

- Zero forced authentication barriers. Unauthenticated guests proceed using an email address and phone number.
- Accordion UI paradigm: Active steps expand smoothly; completed steps collapse into read-only summary panels with an explicit "Edit" button.

### 2.2 Step 1: Delivery Mode & Recipient Details

| Delivery Mode | Technical Trigger | UI Behavior & Data Handling |
| --- | --- | --- |
| **Mode A: Direct Recipient** | `delivery_mode = 'direct'` | Form labels dynamically switch to *"Recipient's Full Name"*, *"Recipient's Delivery Address"*, and *"Recipient's Phone (courier coordination only — price is never shared)"*. Sets `hide_price_on_invoice = true`. |
| **Mode B: Buyer Handover** | `delivery_mode = 'self'` | Standard shipping inputs referencing buyer's identity. `hide_price_on_invoice = false` (default toggleable). |
| **Mode C: WhatsApp Claim** | `delivery_mode = 'addressless'` | Suppresses street address fields. Collects recipient name and optional phone number. Generates a deferred claim link (`/claim/:token`). |

- **Date SLA & Pincode Routing:** Validates delivery pincode against serviceability tables. Enforces product-specific lead times (e.g., standard production days + transit window) through an interactive delivery date selector.

### 2.3 Step 2: Gift Touch & Proof Review

- Comprehensive visual proof cards aggregating all configured personalized items.
- Displays cropped photograph previews, monogram text strings, custom messages, selected gift wrapping aesthetics, and QR digital attachment statuses prior to financial commitment.

### 2.4 Step 3: Payment & Discounts

- Server-validated application of coupon discounts and spendable loyalty balance (`loyalty_transactions`).
- Itemized price breakdown: Subtotal, Customization Surcharges, Gift Packaging, Applicable GST, and Applied Discounts.
- UPI-prioritized Razorpay checkout launcher integration via Razorpay Standard Checkout SDK.

## Step 3: Transactional Backend Workflows (PostgreSQL RPC + Edge Functions)

### 3.1 Atomic Order RPC: `create_order_with_reservation`

The entire order creation lifecycle operates within a single PostgreSQL ACID transaction:

- **Server-Side Authority:** Disregards all client-calculated monetary values. Queries database records directly from `product_variants`, `products`, and `gift_addons`.
- **Discount & Loyalty Verification:** Enforces coupon usage thresholds, expiry dates, and actual account loyalty balances.
- **Status Assertion:** Verifies `products.status = 'active'` and `product_variants.is_available = true`.
- **Always-Available Inventory Decoupling:**
  - If `product_variants.track_inventory = false` (standard print-on-demand / make-to-order catalog): completely bypasses inventory counters and omits reservation locks.
  - If `product_variants.track_inventory = true` (limited-edition drops): issues `SELECT ... FOR UPDATE`, checks `(stock_quantity - reserved_quantity) >= requested_qty`, and writes a 15-minute expiring lock into `stock_reservations`.
- **State Initialization:** Inserts an order with status `pending_payment`, writes immutable records into `order_items`, and links `gift_personalizations`.

### 3.2 Edge Function: `create-razorpay-order`

- Evaluates IP velocity limits and rate limiting via Redis/Upstash.
- Invokes `create_order_with_reservation` RPC to secure database state.
- Communicates server-to-server with Razorpay Orders API:
  - Generates Razorpay Order entity matching exact calculated amount (in paise).
  - Logs transaction lifecycle in `payments` table with status `created`.
  - Returns payload: `{ razorpay_order_id, amount, currency, order_id }`.

### 3.3 Verification Pipeline: `verify-razorpay-payment` & Webhook Handlers

- **HMAC Integrity:** Validates SHA-256 signature server-side using the configured webhook and API secrets:

$$\text{HMAC-SHA256}(\text{order_id} + "|" + \text{payment_id}, \text{secret})$$

- **Out-of-Band Lookup:** Dispatches an independent GET request to the Razorpay Payment Lookup API (`https://api.razorpay.com/v1/payments/{payment_id}`) to assert that status is unequivocally `captured`.
- **Idempotency Safeguard:** Records incoming requests into `payment_webhook_events` with a unique constraint on `provider_event_id`. Duplicate webhook attempts return an immediate `200 OK` without re-executing business logic.
- **State Settlement on Payment Success:**
  - Commits active reservations in `stock_reservations`.
  - Appends an audit record to `inventory_transactions` (`transaction_type = 'sale'`).
  - Transitions order state: `orders.status = 'paid'`.
  - Flushes active `cart_items` for the initiating cart.
  - Computes and writes newly earned points to `loyalty_transactions`.
  - Issues cryptographically random tokens into `gift_claims` (for addressless flows) and `gift_unwrap_cards` (for digital QR add-ons).
  - Enqueues transactional dispatch notifications (Email/SMS/WhatsApp).

### 3.4 Cleanup Cron Engine

- Scheduled cron job running every 5 minutes (`pg_cron` / edge worker):
  - Identifies `stock_reservations` exceeding the 15-minute TTL without associated captured payments.
  - Releases reserved stock allocations.
  - Flags expired abandoned orders with `orders.status = 'expired'`.

## Step 4: Post-Purchase, QR Digital Unwrap & Addressless Claims

### 4.1 Order Confirmation Experience (`/orders/:id/confirmation`)

- **1-Tap Account Creation:** Guests are presented with a seamless conversion card: *"Save your order & claim loyalty points"*, which generates a user credential tied to their checkout email without disrupting flow.
- **Integrated Media Studio:** For orders with QR Greeting add-ons, renders an immediate recording suite allowing senders to record video, capture voice messages, or upload media assets directly. Private access links are simultaneously dispatched via email/WhatsApp.
- **Addressless Share Dashboard:** Mode C buyers receive an actionable interface featuring a *"Share Gift Claim Link on WhatsApp"* trigger loaded with pre-configured recipient messaging.

### 4.2 Recipient Digital Unwrap Portal (`/unwrap/:token`)

- Accessible without user registration; fully optimized for mobile viewports.
- Physics-driven interactive unwrap animation simulating physical unboxing.
- Unlocks sender's personalized media artifact (hosted streaming video, audio playback, or bespoke typography layout).
- Increments internal `scan_count` metrics on access.
- Includes an integrated response element: *"Send a Thank-You Note"*, allowing recipients to transmit immediate notes back to the sender.

### 4.3 Recipient Address Claim Portal (`/claim/:token`)

- Personalized surprise portal hiding all pricing and commercial structures: *"Someone sent you a surprise gift from Giftology!"*.
- Step 1: Recipient specifies delivery pincode (triggers validation against logistical SLAs).
- Step 2: Recipient submits complete address, delivery contact phone number, and preferred arrival window.
- Step 3: Server writes shipping information to `orders.shipping_address_snapshot`, transitions the order status to `processing_fulfillment`, and fires tracking updates to the original purchaser.

## Step 5: Customer Account, Gifting Calendar & Giftology Play

### 5.1 Customer Account Hub (`/account`)

- **Unified Order History:** Detailed view of past purchases featuring an interactive, status-driven tracking timeline.
- **Address Book:** Named location profiles (e.g., "Home", "Mom's Place", "Office") with integrated recipient contact mapping.
- **Curated Wishlist:** Dynamic product and personalization staging area.
- **Rewards Ledger:** Real-time balance and event logs for points earned, points redeemed, and expirations via `loyalty_transactions`.
- **Gifting Calendar:** Engine driven by `gift_reminders`. Users store recurring celebrations (birthdays, anniversaries) with automated notifications dispatched via WhatsApp/Email 14, 7, and 2 days prior to the event.

### 5.2 Giftology Play Interactive Suite (`/play`)

- Ground-up responsive frontend interface connected to preserved Giftology Play relational schemas.
- Gamified brand mechanics yielding micro-rewards, promotional coupons, and loyalty injections directly settled into `loyalty_transactions`.

## Phase 4 Definition of Done (Gate Requirements)

```
[ ] Always-Available Items: Complete test-mode purchase successfully for items where 
    track_inventory = false, even when stock_quantity = 0.
[ ] Limited-Edition Reservations: Items where track_inventory = true hold reservations 
    for 15 minutes, automatically releasing allocations upon session abandonment.
[ ] Webhook Idempotency: Replaying identical Razorpay webhook payloads produces exactly 
    one successful transaction execution without duplicating ledger entries or token records.
[ ] Cross-Platform Integrity: Guest checkout, addressless recipient claim (/claim/:token), 
    and QR digital unwrap (/unwrap/:token) render and function flawlessly across iOS Safari 
    and Android Chrome viewports.
```

---
