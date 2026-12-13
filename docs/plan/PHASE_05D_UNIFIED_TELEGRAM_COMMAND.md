# PHASE 5D: UNIFIED TELEGRAM COMMAND CENTER (PRODUCT INTAKE + FULL AGENT CONTROL)

Architectural and implementation specification for the unified mobile administrative bot. Operates via Edge Functions, providing zero-latency synchronization with the Web Admin panel across inventory auto-intake, autonomous agent orchestration, and customer escalations.

Prerequisite: Phases 5B & 5C approved. Referenced standard: `00_MASTER_CONTEXT.md`.

## System Overview & Endpoint Target

The command center exposes a single authenticated webhook to receive updates from the Telegram Bot API:

- Endpoint: `POST /functions/v1/telegram-admin-webhook`
- Target Architecture: Deno-based Supabase Edge Function connected to PostgreSQL with Row-Level Security (RLS) enforcement.
- Scope: Product Auto-Listing (Phase 5B), Admin AI Agent Management (Phase 5C), and Support Escalation Relay (Phase 5E).

## Step 1: Security Model & Unified Message Router

### 1.1 Webhook Verification & Identity Hardening

Every incoming HTTP request must clear two perimeter validation gates prior to JSON payload parsing:

- Header Authentication: Inspect incoming `X-Telegram-Bot-Api-Secret-Token`. Must match constant secret `TELEGRAM_WEBHOOK_SECRET` stored in Supabase Vault. Return `401 Unauthorized` on mismatch or absence.
- Secret Storage: Store `TELEGRAM_BOT_TOKEN` and `TELEGRAM_WEBHOOK_SECRET` strictly in Supabase Edge Secrets. Never expose them via database tables or client-accessible views.
- RBAC Identity Mapping: Inspect `message.from.id` or `callback_query.from.id`. Query table `telegram_authorized_users` where `telegram_user_id = :id` and `is_active = true`.
- Role Inheritance: Join on `profiles.id = telegram_authorized_users.profile_id`. Extract `profiles.role` (`owner`, `admin`, `inventory_manager`). Terminate requests immediately with an unauthenticated inline response if the mapping is absent or marked inactive.

### 1.2 Anti-Replay Nonce Verification Architecture

All inline keyboard actions append a cryptographic single-use nonce to their callback data strings:

| Field Name | Type | Constraints / Purpose |
| --- | --- | --- |
| `nonce` | `UUID` | Primary Key, generated on keyboard creation |
| `telegram_user_id` | `BIGINT` | Bound to the authorized issuing user |
| `action_type` | `VARCHAR(64)` | Callback intent (e.g., `approve_run`, `publish_catalog`) |
| `payload` | `JSONB` | Execution context, entity IDs, target state |
| `is_consumed` | `BOOLEAN` | Defaults to `false`, set to `true` inside atomic lock |
| `expires_at` | `TIMESTAMPTZ` | Defaults to `NOW() + INTERVAL '15 minutes'` |

```sql
-- Atomic consumption function executed on every callback_query
CREATE OR REPLACE FUNCTION consume_telegram_nonce(
  p_nonce UUID,
  p_user_id BIGINT
) RETURNS TABLE (valid BOOLEAN, payload JSONB, action_type VARCHAR) AS $$
DECLARE
  v_row telegram_callback_nonces%ROWTYPE;
BEGIN
  SELECT * INTO v_row
  FROM telegram_callback_nonces
  WHERE nonce = p_nonce
    AND telegram_user_id = p_user_id
    AND is_consumed = false
    AND expires_at > NOW()
  FOR UPDATE;

  IF FOUND THEN
    UPDATE telegram_callback_nonces
    SET is_consumed = true
    WHERE nonce = p_nonce;
    RETURN QUERY SELECT true, v_row.payload, v_row.action_type;
  ELSE
    RETURN QUERY SELECT false, NULL::JSONB, NULL::VARCHAR;
  END IF;
END;
$$ LANGUAGE plpgsql SECURITY DEFINER;
```

---

### 1.3 Unified Incoming Message Router Matrix

The edge function evaluates incoming Telegram update payloads down a strict hierarchy:

- Escalation Reply: If `message.reply_to_message` exists and references a message linked to an active `support_escalation_id` in `telegram_escalation_threads`, route payload directly to Phase 5E Customer Support Relay.
- Visual/Archive Ingestion: If `message.photo`, `message.document` (with image MIME or `.zip`), or `message.media_group_id` exists, trigger the Phase 5B Product Auto-Lister flow.
- Interactive Commands: If `message.text` begins with `/agent`, `/automations`, `/approvals`, `/runs`, `/status`, `/cancel`, or matches free-form text without an active intake session, invoke the Phase 5C Admin AI Agent interview engine.

## Step 2: Telegram Product Auto-Listing Flow (Connected to Phase 5B)

### 2.1 Multi-Format Media Ingestion Pipeline

- Single Photo / Raw Document: Ingest raw image bytes. Read caption shorthand using syntax pattern `[Title] | [Price] | [Optional SKU]`. Extract values if matched.
- Multi-Photo Media Groups (`media_group_id`): Group incoming media frames over a 3-second temporal window using `telegram_media_buffer`. Consolidate frames (2–10 angles) under a single `intake_batch_id` pointing to one `product_intake_item`.
- Zipped Folder Batch Extraction (`.zip` up to 20 MB):
  - Security Limits: Impose a max file count of 50 items and maximum uncompressed payload of 100 MB. Block execution if traversal patterns (`../` or absolute root links) are detected.
  - Folder Heuristics: Root-level images map to individual products (1 image = 1 intake item). Named subdirectories group all nested images into a single multi-photo product entity.
  - Structured Overrides: Parse `prices.csv` at archive root if present. Auto-populate `title`, `base_price`, `sku`, and `weight_grams` across matching folder names or file basenames.
- De-duplication Protocol: Compute SHA-256 hash over initial file bytes. Query `product_media` and `product_intake_items`. If hash exists, abort downstream AI inference, alert owner via chat, and link to existing asset (0 LLM tokens burned).

### 2.2 Setup Configuration Prompt ("Ask Owner First")

Before dispatching computational rendering tasks, reply to the user with an interactive configuration card:

- Image Processing Modes: `[Free Studio $0]` (rembg fallback), `[AI Editorial]` (SDXL background expansion), `[Raw 4:5]` (pure scale/crop).
- Background Selection: `[Alabaster (#F8F9FA)]`, `[Pure White (#FFFFFF)]`.
- Video Engine Generation: `[No Video]`, `[5s Spin]`, `[8s Editorial Reel]`, `[10s Showcase]`.
- Infrastructure Dispatch: Tasks write directly to `product_intake_queue`. The Edge Function checks for an active local/VPS worker via `worker_heartbeats`. If an active worker exists (heartbeat < 30s), set status to `queued_for_worker` ($0 rembg + FFmpeg execution). If no worker is active within 30s, automatically prompt or route to Cloud API providers.

### 2.3 Conversational Price Interrogation Flow

Inventory control principles require explicit pricing without blocking intake on inventory numbers:

```json
[System Ingestion Notice]
Uploaded: Pastel Ceramic Mug
Missing Field: Retail Price

Bot Prompt: "Reply with retail price in ₹ for Pastel Ceramic Mug (e.g. 499) or tap [Skip Draft]"
```

---

- Stock Rules: Omit stock and tracking interrogations. Set `is_available = true` and `track_inventory = false` automatically in PostgreSQL.
- Validation: Parse free-text numeric entries (e.g., "Rs 499", "499/-", "499.00"). Update `product_intake_items.base_price` on receipt.

### 2.4 Preview, Approval, and Transactional Catalog Commit

Render finalized 4:5 aspect ratio media assets and an inline Telegram media group card containing computed fields:

- Summary Data: Title, SKU, Base Price, Category Tag, Variant Count, Status (`Draft Pending`).
- Inline Buttons: `[Publish Live]`, `[Save Draft]`, `[Edit Price/Title]`, `[Regenerate Assets]`, `[Skip]`. For zip batches containing >1 product, attach `[Open in Admin Batch View]`.
- Database Execution: Trigger stored procedure `commit_intake_item_to_catalog(item_id, target_status)`. Commits rows atomically across `products`, `product_variants`, `product_media`, and `inventory_levels` in a single transaction.

## Step 3: Admin AI Agent Orchestration (Connected to Phase 5C)

### 3.1 Conversational Clarification State Machine

Telegram-based conversational interviews are persisted in the `telegram_agent_sessions` relation:

```sql
CREATE TABLE telegram_agent_sessions (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  telegram_user_id BIGINT NOT NULL,
  chat_id BIGINT NOT NULL,
  state VARCHAR(32) NOT NULL DEFAULT 'interviewing', -- 'interviewing', 'dry_run_ready', 'completed'
  raw_prompt TEXT NOT NULL,
  questions JSONB NOT NULL DEFAULT '[]'::JSONB,
  answers JSONB NOT NULL DEFAULT '{}'::JSONB,
  current_q_index INT NOT NULL DEFAULT 0,
  compiled_automation_id UUID REFERENCES admin_automations(id),
  expires_at TIMESTAMPTZ NOT NULL DEFAULT (NOW() + INTERVAL '2 hours'),
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

---

- Interrogation Sequence:
  1. User triggers `/agent <command>` or sends an instruction (e.g., "Pause ads and discount dead stock by 20%").
  2. The webhook invokes Edge Function `agent-clarify-automation`.
  3. The Edge Function populates `questions` array with dynamic input schemas:
    - `single_select` / `toggle`: Renders inline keyboard buttons directly in Telegram.
    - `multi_select`: Emits persistent inline keyboard with dynamic Unicode checks (✓) and a terminal `[Done]` button.
    - `number_input` / `schedule_picker`: Renders common preset buttons alongside an open text prompt listener.
  4. Interruption Handling: At any step, `[Continue in Web Admin]` generates a deep link referencing `telegram_agent_sessions.id`. Users can also invoke `/cancel` to tear down the session.

### 3.2 Dry-Run Verification Engine & Visual Output

Once the question sequence reaches index completion, call `agent-compile-and-dryrun`. Transmit a unified Markdown review card:

```
[AUTOMATION PREVIEW]
Name: Archive Stale Drafts & Apply Discount
Trigger: Weekly on Monday @ 09:00 IST
Blast Radius: 14 Products Affected
Safety Floors: Min Price >= ₹299, Active Campaigns Excluded

Top Affected Records:
• SKU-MUG-01: Pastel Mug (₹499 -> ₹399)
• SKU-BOWL-04: Stoneware Bowl (₹899 -> ₹719)
• SKU-PLT-09: Minimalist Plate (₹650 -> ₹520)
[+11 additional items staged]
```

---

Callback Options (Nonce-Protected):

- `[Run Once Now]`: Triggers ad-hoc execution worker; logs to `admin_activity_logs`.
- `[Save & Activate]`: Inserts automation into `admin_automations` with `status = 'active'`.
- `[Save Paused]`: Saves definition with `status = 'paused'`.
- `[Refine Answers]`: Resets `current_q_index` back to 0.
- `[Cancel]`: Purges session state.

### 3.3 Fleet Management & Remote Commands

```
   Store Owner / Admin Mobile Device
                 │
                 ▼
 ┌────────────────────────────────┐
 │ /functions/v1/                 │
 │ telegram-admin-webhook         │
 └───────┬───────────────┬────────┘
         │               │
  Inline Callback        Slash Command
         │               │
         ▼               ▼
 ┌───────────────┐ ┌──────────────────────────────────────────────┐
 │ Nonce Lock    │ │ Command Dispatch Router                      │
 │ Verification  │ ├──────────────┬──────────────┬────────────────┤
 └───────┬───────┘ │ /automations │ /approvals   │ /runs, /status │
         │         └──────┬───────┴──────┬───────┴────────┬───────┘
         ▼                │              │                │
 ┌────────────────────────┴──┐           │                │
 │ PostgreSQL Engine         │           ▼                ▼
 │ • admin_automations       │ ┌──────────────────┐ ┌──────────────────┐
 │ • admin_automation_runs   │ │ Approve / Reject │ │ Telemetry & Live │
 │ • admin_activity_logs     │ │ Blast Radius Run │ │ Rollback Engine  │
 └───────────────────────────┘ └──────────────────┘ └──────────────────┘
```

---

The bot monitors administrative operations via dedicated slash commands:

- `/automations`: Queries `admin_automations`. Renders paginated list (5 items/page) with controls: `[Pause]`, `[Resume]`, and `[Dry-Run & Run Now]`.
- `/approvals`: Polls `admin_automation_runs` filtered by `status = 'awaiting_approval'`. Automatically handles alerts for jobs exceeding blast radius thresholds (e.g., >50 rows modified). Emits explicit `[Approve & Execute]` and `[Reject]` actions. Proactive alert cards are pushed to Telegram instantly when thresholds are crossed.
- `/runs`: Lists the 10 most recent execution runs with statuses and affected item totals. If a run contains a populated `admin_automation_snapshots` foreign key, display a two-step `[Rollback]` verification button:
  - Step 1: User taps `[Rollback Run #481]`.
  - Step 2: Keyboard updates to `[Confirm Rollback - Changes Cannot Be Undone]`. Once confirmed, the snapshot is restored and audit trails update.
- `/status`: Pulls a real-time operational dashboard: Today's Gross Revenue & Settled Orders, Personalization Proofs Awaiting Customer Review, Unclaimed Addressless Gifts, Unresolved Phase 5E Support Escalations, Active Background Automations Count, and Current Month AI Token Spend vs. FinOps Hard Cap.

## Step 4: Admin Settings Sync (/admin/settings)

The web administrative dashboard integrates a configuration module titled "Telegram Command Center" to oversee remote access:

- Authorized Staff Management: Interface to view, link, or revoke `telegram_authorized_users`. Displays Telegram User ID, Linked Profile, Role, and Authorization Timestamp.
- Webhook Health Monitoring: Interface reporting real-time metrics including Last Delivery Status, Latency (ms), Target URL, and an on-demand `[Test Webhook Ping]` action.
- Processing Infrastructure Telemetry: Real-time status badge of the optional local/VPS background media worker (checks timestamp of incoming `worker_heartbeats`).
- Notification Toggles: Granular toggles to dispatch mobile alerts on: Critical System Errors, Approvals Exceeding Blast Limits, Support Escalations, and Daily Morning Metric Summaries.

## Phase 5D Definition of Done (Gate)

Prior to promoting Phase 5D to operational status, the implementation must satisfy all testing criteria:

1. Perimeter Defense: Incoming payloads without valid `X-Telegram-Bot-Api-Secret-Token` or with unknown `message.from.id` identifiers return `401 Unauthorized` without exposing error traces or touching business logic.
2. Media Processing: Single photos, native albums (`media_group_id`), and `.zip` archives unpack cleanly under sandbox limits, run SHA-256 deduplication, prompt for missing prices without requesting stock counts, and execute transactional commits via `commit_intake_item_to_catalog`.
3. Conversational Agent Parity: Free-text inputs sent via Telegram successfully trigger `agent-clarify-automation`, transition through interview questions, compile dry-run impact matrices, and persist active or paused automations to `admin_automations`.
4. Fleet Control Synchronization: Remote slash commands (`/automations`, `/approvals`, `/runs`, `/status`) execute cleanly with two-step state rollbacks, maintaining parity across the web UI, database records, and `admin_activity_logs`.
5. Nonce Integrity: Every inline button interaction validates and burns its unique nonce in `telegram_callback_nonces`. Second clicks or actions after the 15-minute expiration window are rejected.
