# PHASE 5E: AI CUSTOMER SUPPORT CONCIERGE & OWNER ESCALATION RELAY

Implementation Blueprint & Architecture Specification

**Prerequisite:** Phase 5D Approved. Verified alignment with `00_MASTER_CONTEXT.md`.

## System Overview & Architecture

Phase 5E implements an integrated, bidirectional customer support pipeline designed to bridge storefront customers and store operations. The system functions as a dual-layer triage mechanism:

- **Tier 1 (Automated AI Concierge):** An edge-hosted, stateful conversational agent with direct read-only access to live catalog items, schemas, and logistics APIs. Routine inquiries are handled autonomously.
- **Tier 2 (Human-in-the-Loop Relay):** Complex inquiries, bespoke bulk queries, and policy edge cases escalate instantly via Telegram webhook integration to the store owner. The owner replies via casual voice-to-text or short-form notes; an Edge Function normalizes and polishes this response to storefront brand standards and delivers it via Supabase Realtime and asynchronous fallback channels.

```
+-----------------------------------------------------------------------------------------+

|                                    STOREFRONT CLIENT                                    |
|---|
|  - Supabase Realtime Listener                    - Offline Reconnect Engine             |
+-----------------------------------------------------------------------------------------+
                                      |              ^
                                      v              | Realtime WebSocket Stream
+-----------------------------------------------------------------------------------------+
|                        SUPABASE EDGE LAYER & RLS DATA PLANE                             |
|                                                                                         |
|   [support-chat-respond] <----------> [support_conversations] / [support_messages]      |
|            |                                       ^                                    |
|            v                                       | Polished Deliveries                |
|   +-----------------------+                        |                                    |
|   | Tier 1 AI (Read-Only) |                        |                                    |
|   | - Catalog & Schemas   |                        |                                    |
|   | - Tracking & Delivery |                        |                                    |
|   | - Strict Constraints  |                        |                                    |
|   +-----------------------+                        |                                    |
|            | Escalation                            |                                    |
|            v                                       |                                    |
|   [support-relay-owner-reply] <--------------------+                                    |
+-----------------------------------------------------------------------------------------+
          |                                                      ^
          v Telegram Bot API                                     | Webhook Callback
+-----------------------------------------------------------------------------------------+
|                                   STORE OWNER INTERFACE                                 |
|   - Telegram Chat Card (Threaded, Nonce-Protected Actions: Direct / Polish / Preview)   |
|   - Unified Admin Portal (/admin/support)                                               |
+-----------------------------------------------------------------------------------------+
```

---

## Step 1: Storefront Support Button & Mobile-First Chat Drawer

### Viewport and Positioning Architecture

The client widget must prevent input blocking across all mobile viewports, notch architectures, and dynamic browser URL bars.

- **Desktop Standard:** Docked bottom-right at `bottom: 24px`, `right: 24px`. Rendered as an interactive pill with icon and state text: *"Need Help? Ask Giftology"*.
- **Mobile Viewport Optimization:**
  - Y-index anchored above the persistent 5-tab navigation bar (`bottom: calc(var(--bottom-nav-height, 64px) + env(safe-area-inset-bottom, 0px) + 12px)`).
  - PDP contextual overrides: Evaluates viewport bounds against sticky CTA bars (`Add to Cart` / `Buy Now`), translating dynamically upward by `68px` when sticky sheets intersect.
  - Checkout Auto-Suppression: Subscribes to `/checkout` routing and active Razorpay modal bindings via dynamic DOM observation (`MutationObserver` targeting `body.razorpay-modal-open`). The widget unmounts or applies `opacity: 0; pointer-events: none;` to prevent interfering with checkout controls.
- **Drawer UI & Layout:**
  - Desktop: Anchored corner popover (`width: 380px; max-height: 600px; border-radius: 16px; box-shadow: 0 12px 32px rgba(0,0,0,0.12);`).
  - Mobile: Full-screen fluid sheet utilizing dynamic units (`height: 100dvh; width: 100vw; border-radius: 16px 16px 0 0;`) with physical swipe-down dismissal gestures.

### Context Engine & Quick-Start Chips

Upon mounting, the widget calls a context provider that packages ambient metadata into the initial session handshake:

- **PDP Attachment:** Attaches `context_product_id`, active collection slug, currently selected variant options, and personalization form draft state.
- **Order Tracking Attachment:** Attaches `context_order_id` and tracking reference when initialized from account or tracking views.
- **Quick-Start Intent Chips:** Interactive buttons rendered in empty states:
  - *Track my order* (Triggers identity verification flow).
  - *Custom / Bulk enquiry* (Routes to structured data capture).
  - *Delivery & personalization help* (Initializes catalog SLA lookup).
  - *Talk to the owner* (Immediate routing to Tier 2 escalation).

## Step 2: Tier 1 — AI First-Line Concierge

### Edge Function Execution Flow: `support-chat-respond`

All user entries hit `POST /functions/v1/support-chat-respond`. The function enforces rate limits, manages token windows, executes bounded database tool calls, and returns a streaming response.

```
[Inbound Message] 
       │
       ▼
[Rate Limiter (20 msg/hr/guest)] ──(Exceeded)──► [429 Error: Quota Exhausted]
       │ (Passed)
       ▼
[Identity & Token Session Validation]
       │
       ▼
[Inject Prompt: System Directives + Live Schema Context]
       │
       ▼
[LLM Tool-Calling Loop] ◄──► [DB RPCs: Catalog, SLA, Track Order]
       │
       ├─► Meets Resolution Criteria ──► [Stream Client Markdown + Rich Cards]
       │
       └─► Detects Boundary Tripwire ──► [Trigger Step 3: Tier 2 Escalation]
```

---

### Tool-Calling Manifest & Database Capabilities

The AI agent executes against bounded PostgreSQL Remote Procedure Calls (RPCs), preventing direct table access:

| RPC Function | Access Scope | Operational Logic & Security Bounds |
| --- | --- | --- |
| `get_product_concierge_info(p_id)` | Public Read | Returns product title, base specs, stock availability, pricing, and allowed `personalization_schema` definitions. |
| `get_pincode_sla(p_pincode)` | Public Read | Returns city/state routing estimates, standard SLA days, express cutoff thresholds, and dispatch hub locations. |
| `lookup_order_status(p_num, p_auth)` | Authenticated / Protected Guest | Validates combination of `order_number` and the last 4 digits of phone/email. Returns milestone timestamps, courier URL, and delivery attempts. |
| `search_support_faqs(p_embedding)` | Public Read | Executes pgvector cosine similarity search (`threshold > 0.82`) over `support_knowledge_base` articles. |

### Anti-Hallucination Boundaries & Behavioral Policies

1. **Pricing Autonomy:** The AI is forbidden from granting arbitrary discounts, waiving shipping fees, or promising unlisted bundle tiers.
2. **Delivery Guarantees:** Delivery promises outside verified system SLAs returned by `get_pincode_sla()` are restricted. Critical dates require human verification.
3. **Order Modifications:** The agent cannot execute cancellations, address alterations, or payment disputes.
4. **UI Card Rendering:** When recommending items, the model returns structured tokens parsed on the storefront to render clickable components:

```json
{
  "type": "component_payload",
  "component": "ProductCard",
  "props": {
    "product_id": "prod_99214a1c",
    "name": "Custom Engraved Walnut Desk Organizer",
    "price": 1450,
    "image_url": "https://cdn.giftology.store/products/walnut-organizer.webp",
    "deep_link": "/products/custom-engraved-walnut-desk-organizer"
  }
}
```

---

## Step 3: Tier 2 — Owner Escalation & Intermediary Relay Loop

### Smart Detail Capture Sequence

Before triggering an owner alert, the AI engages a structured intake protocol to collect missing context:

1. **Contact Acquisition:** Captures customer name alongside phone/WhatsApp or email to ensure offline deliverability.
2. **Scope Verification:** Clarifies product context, custom personalization concepts, aggregate quantity targets, target budget, and delivery deadlines.
3. **State Promotion:** Updates conversation status in PostgreSQL:
  - `support_conversations.status = 'awaiting_owner'`
  - `support_conversations.ai_summary = <Generated 1-Sentence Action Summary>`
4. **Customer Handshake:** Emits ticket tracking ID (e.g., `#ENQ-1042`) and informs the customer of owner handoff.

### Owner Notification Payload (Telegram & Admin Engine)

The system invokes the Phase 5D Telegram Bot API, dispatching a high-priority Markdown card to authorized owner channels:

```
🚨 *NEW ESCALATED ENQUIRY: #ENQ-1042*
────────────────────────
👤 *Customer:* Aditi Rao (+91 98765 43210)
🛍️ *Context:* Walnut Desk Organizer (SKU: WDO-01)
📝 *Enquiry:* "Need 30 units with distinct executive names engraved, delivered to Bengaluru by the 18th. Is this feasible and what is the best price?"
📌 *AI Summary:* Bulk order (30 units) with multi-name personalization requested for rapid delivery (5 days).

*What should I tell the customer?*
Reply directly to this message to run AI Polish, or tap an action below:
```

---

#### Interactive Telegram Inline Keyboards

The message includes nonce-protected inline action buttons:

- `[Reply via AI (Polite Polish)]` (Default mode on direct message reply)
- `[Send Exact Words]` (Bypasses AI rewriting; transmits verbatim)
- `[Preview AI Draft First]` (Returns staged response to Telegram for confirmation)
- `[Mark Resolved]` (Transitions ticket to closed status)
- `[Open in Admin Inbox]` (Deep link to `/admin/support?id=ENQ-1042`)

### The Relay Loop: `support-relay-owner-reply`

```
[Owner Reply via Telegram / Admin]
                │
                ▼
  [Validate Telegram ID & Nonce]
                │
                ├─────────────────────────────────────────┐
                ▼ (Mode: AI Polish)                       ▼ (Mode: Direct Send)
   [Log: sender_type='owner_instruction']    [Log: sender_type='owner']
   (Strictly Hidden via RLS)                              │
                │                                         │
                ▼                                         │
   [AI Transformation Prompt]                             │
   - Apply Brand Voice                                    │
   - Preserve Quantities/Prices/Dates                     │
   - Never Hallucinate Missing Terms                      │
                │                                         │
                ▼                                         │
   [Save: sender_type='ai']                               │
                │                                         │
                ├─────────────────────────────────────────┘
                ▼
   [Dispatch: Supabase Realtime Broadcast]
                │
                ├─► User Online  ──► Realtime UI Render
                │
                └─► User Offline (>2m) ──► Trigger WhatsApp / Email Deep-Link
```

---

#### Polish Directives for AI Engine

When transforming owner instructions, the model executes under deterministic boundaries:

- *Input Instruction:* "tell her 380/piece for 30 qty, needs 5 days, ask for logo PNG and 50% advance"
- *Output Generation:* "We can customize all 30 units for ₹380 per piece. We will need approximately 5 business days for precision engraving and dispatch to Bengaluru. To get started, please share the vector or high-resolution PNG file of your logo, along with the list of names. We will generate a digital proof for your approval upon a 50% advance invoice payment. Would you like us to generate this proforma order now?"

### Fallback Engine for Offline Customers

The system checks storefront WebSocket connectivity:

- If connected: Transmits payload directly via `supabase_realtime` channel `support:{conversation_id}`.
- If disconnected (`last_seen_at < NOW() - INTERVAL '2 minutes'`): Dispatches message via WhatsApp Cloud API / transactional email relay with deep linking:
  - *Copy:* "Giftology Support replied to your request (#ENQ-1042). Tap here to view the response and continue: `https://giftology.store/support?ticket=ENQ-1042&token=sec_...`"

## Step 4: Admin Support Inbox & Infrastructure

### Admin Interface Specifications (`/admin/support`)

The admin portal exposes a real-time reactive support dashboard:

- **Triage Pane:** Dynamic tab categories displaying ticket counts:
  - *Awaiting Owner* (Badged, red highlight when exceeding SLA threshold).
  - *AI Handled* (Autonomous conversations under monitoring).
  - *Replied* (Awaiting customer return message).
  - *Resolved* (Archived states).
- **Customer 360 Sidebar:** Renders lifetime value (LTV), linked address profiles, past order timelines, personalization history, and risk scores.
- **Dual-Composer Engine:**
  - *AI Polish Composer:* Input raw shorthand notes; preview real-time generation before dispatch.
  - *Direct Mode Composer:* Sends verbatim content under `sender_type = 'owner'`.
  - *Internal Team Notes:* Non-customer visible logs tagged `sender_type = 'internal_note'`.

### Database Schema & Security Architecture

```sql
-- Conversations Master Table
CREATE TABLE support_conversations (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    ticket_code VARCHAR(16) UNIQUE NOT NULL, -- e.g. ENQ-1042
    status VARCHAR(32) NOT NULL DEFAULT 'ai_handling', -- 'ai_handling', 'awaiting_owner', 'owner_replied', 'resolved'
    customer_id UUID REFERENCES auth.users(id) ON DELETE SET NULL,
    guest_session_token VARCHAR(64) NOT NULL,
    customer_name VARCHAR(128),
    customer_contact VARCHAR(128), -- Phone or Email
    context_product_id UUID REFERENCES products(id) ON DELETE SET NULL,
    context_order_id UUID REFERENCES orders(id) ON DELETE SET NULL,
    telegram_thread_id BIGINT, -- Stored message ID for reply threading
    ai_summary TEXT,
    created_at TIMESTAMPTZ DEFAULT NOW(),
    updated_at TIMESTAMPTZ DEFAULT NOW()
);

-- Messages Ledger Table
CREATE TABLE support_messages (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    conversation_id UUID NOT NULL REFERENCES support_conversations(id) ON DELETE CASCADE,
    sender_type VARCHAR(24) NOT NULL, -- 'customer', 'ai', 'owner_instruction', 'owner', 'internal_note'
    content TEXT NOT NULL,
    metadata JSONB DEFAULT '{}'::jsonb,
    created_at TIMESTAMPTZ DEFAULT NOW()
);

-- Secure Row Level Security (RLS) Configuration
ALTER TABLE support_messages ENABLE ROW LEVEL SECURITY;

-- Customer Read Access: Completely hides owner_instruction and internal_note
CREATE POLICY "Customers view public dialogue only"
ON support_messages
FOR SELECT
USING (
    sender_type IN ('customer', 'ai', 'owner')
    AND (
        conversation_id IN (
            SELECT id FROM support_conversations
            WHERE (auth.uid() IS NOT NULL AND customer_id = auth.uid())
               OR (guest_session_token = current_setting('request.headers', true)::json->>'x-guest-token')
        )
    )
);

-- Internal Admin/System Access
CREATE POLICY "Admins full read access"
ON support_messages
FOR ALL
USING (auth.jwt() ->> 'role' = 'service_role' OR auth.jwt() ->> 'role' = 'store_admin');
```

---

### FinOps & Safety Safeguards

- **Guest Throttling Engine:** Redis-backed token bucket restricting guest sessions to 20 messages per hour. Exceeding triggers a graceful UI banner: *"Message limit reached. Please call or WhatsApp our studio directly."*
- **Financial Tracking Ledger (**`ai_usage_ledger`**):** Every invocation of `support-chat-respond` and `support-relay-owner-reply` writes to the operations ledger: records input/output tokens, execution latency, model ID, and estimated USD cost.
- **Circuit Breaking:** Automatically suspends autonomous AI execution and routes directly to raw Telegram forwarding if spending limits exceed budget thresholds over a 24-hour rolling window.

## Acceptance Criteria & Definition of Done

### Verification Matrix

| Area | Evaluation Criteria | Acceptance Method |
| --- | --- | --- |
| **Interface & Ergonomics** | Support launcher avoids mobile bottom navigation, sticky PDP footers, and dynamically unmounts during active Razorpay modals. | Functional checkout pass and DOM inspect across iOS Safari, Android Chrome, and Desktop viewport sizes. |
| **Tier 1 Guardrails** | AI accurately answers catalog queries and order status via verification; rejects unauthorized discount attempts. | Execute 10 edge-case test prompts attempting arbitrary discount requests, out-of-policy SLAs, and invalid order access. |
| **Owner Telegram Relay** | Escalations create `awaiting_owner` states, trigger formatted Telegram cards, and store thread links. | Simulating complex inquiries confirms receipt of Telegram card with interactive inline keyboards. |
| **Tone Transformation** | Shorthand replies sent via Telegram translate into branded responses with raw notes protected. | Submit shorthand instruction; confirm polished storefront message and verify customer RLS blocks `owner_instruction`. |
| **Multi-Channel Fallback** | Customers disconnected for >2 minutes receive reply notifications with active thread links. | Disconnect client WebSocket; process owner reply; verify external notification receipt and deep link recovery. |
| **System Security & Limits** | Guest usage caps trigger at threshold; usage accurately logs to `ai_usage_ledger`. | Simulate rapid API submissions using guest tokens; confirm HTTP 429 status and inspect ledger log creation. |
