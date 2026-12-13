# PHASE 5C: ADMIN AI AGENT BAR & DYNAMIC AUTOMATION BUILDER (/admin)

Prerequisite: Phase 5B approved. Read 00_MASTER_CONTEXT.md.

## Objective

Embed a persistent AI Agent Bar across the Admin Control Center so authorized staff can automate any repetitive store task in plain language. To guarantee operational accuracy and eliminate accidental bulk mutations, the agent enforces a structured multi-question clarification interview and generates a read-only Dry-Run Impact Preview before executing, scheduling, or persisting any automation.

## Architecture Overview

```
                      ┌──────────────────────────────────────────────┐
                      │    Admin Agent Bar (Cmd+J / Ctrl+J)          │
                      │  - Intent Input & Starter Chips              │
                      └──────────────────────┬───────────────────────┘
                                             │
                                             ▼
                      ┌──────────────────────────────────────────────┐
                      │ Edge: agent-clarify-automation               │
                      │  - Reads live schema & catalog metadata      │
                      │  - Emits 3-6 tailored UI controls (JSON)     │
                      └──────────────────────┬───────────────────────┘
                                             │ [User Q&A Inputs]
                                             ▼
                      ┌──────────────────────────────────────────────┐
                      │ Edge: agent-compile-and-dryrun               │
                      │  - Validates Zod recipe                      │
                      │  - Read-only execution against live DB       │
                      │  - Computes blast radius & impact metrics    │
                      └──────────────────────┬───────────────────────┘
                                             │
                     ┌───────────────────────┴───────────────────────┐
                     ▼                                               ▼
         [Run Once / Direct Trigger]                     [Save & Activate / Draft]
                     │                                               │
                     ▼                                               ▼
      ┌─────────────────────────────┐                 ┌─────────────────────────────┐
      │ Edge: run-admin-automation  │                 │ Table: admin_automations    │
      │  - Enforces RBAC & Tools    │                 │  - pg_cron (5-min schedule) │
      │  - Blast-radius checks      │                 │  - PostgreSQL Event Triggers│
      │  - Writes snapshots         │                 └──────────────┬──────────────┘
      └──────────────┬──────────────┘                                │
                     │                                               ▼
                     │◄──────────────────────────────────────────────┘
                     ▼
      ┌─────────────────────────────┐
      │  Rollback & Audit Tracing   │
      │  - admin_automation_runs    │
      │  - admin_auto_snapshots     │
      └─────────────────────────────┘
```

---

## Step 1: Persistent Agent Bar & Adaptive Clarification Interview

The interface is pinned universally within the `/admin` shell (`Cmd+J` / `Ctrl+J`, and a responsive `100dvh` bottom drawer on viewport widths below 768px). It is completely excluded from public storefront bundles.

### Stage 1 — Intent Capture

- **Natural-Language Entry:** Global input bar styled with single-line entry defaulting to `"What repetitive task should I automate for you?"`.
- **Quick Starter Chips:**
  - Auto-tag products for Gift Finder
  - Slow-mover weekend discount
  - Pause seasonal items automatically
  - Daily 9 PM orders & support digest
  - Auto-fill missing SEO metadata

### Stage 2 — Adaptive Multi-Question Interview (`agent-clarify-automation`)

The Edge Function inspects raw intent alongside tenant metadata (product categories, collections, active gift tags, RBAC staff roles, and configured notification hooks) to produce 3 to 6 structured parameter questions.

| Question Type | UI Component | Example Usage |
| --- | --- | --- |
| `single_select` | Pill Group / Segmented Control | Run once now vs. Recurring schedule vs. Event-driven trigger |
| `multi_select` | Checkbox Popover / Multi-Pill | Target collections, delivery hubs, alert targets (Admin, Telegram, Email) |
| `number_input` | Numeric Stepper with units | Discount percentage (%), safety floor (₹), inactivity window (Days) |
| `schedule_picker` | Cron Builder / Time Picker | Execution cadence strictly normalized to `Asia/Kolkata` (IST) |
| `toggle` | Boolean Switch | Super-admin approval requirement, auto-revert timeout (e.g., 48 hours) |

*The interview permits at most one brief refinement round if an initial response introduces dependencies or requires conditional parameter extraction.*

### Stage 3 — Compiled Recipe & Mandatory Dry-Run Preview (`agent-compile-and-dryrun`)

The engine compiles the raw conversation into an immutable, Zod-validated workflow recipe (`admin_automations.recipe`) restricted to allowlisted primitives.

- **Simulation:** Executes a read-only transaction simulation against live PostgreSQL state without committing mutations.
- **Impact Readout:**
  - Human-readable trigger specifications and dynamic thresholds.
  - Safety floors evaluated (e.g., `"14 variants matched · Avg discount ₹75 · 2 skipped due to ₹450 price floor"`).
  - Expandable tabular diff displaying affected IDs, target columns, current values, and simulated proposed values.
- **Control Actions:** `[Run Once Now]`, `[Save & Activate Automation]`, `[Save as Paused Draft]`, `[Refine Answers]`.

## Step 2: Allowlisted Automation Tool Registry & Safety Rails

All workflow executions funnel through the Edge Function `run-admin-automation`. Arbitrary DDL/DML, dynamic SQL compilation, and hard-delete operations are strictly blocked at the runtime level.

### Registry Primitives

| Domain | Operation Type | Tool Function Identifier | Operational Scope |
| --- | --- | --- | --- |
| **Catalog & Discovery** | Query | `query_products` | Filters on categories, inventory availability, sales velocity, tags, SEO status. |
|  | Action | `update_product_fields` | Modifies status, display metadata, vendor tags, and taxonomy. |
|  | Action | `toggle_variant_availability` | Toggles variant inventory switches without schema mutation. |
|  | Action | `assign_gift_tags` | Appends or syncs predefined algorithmic gift tags. |
|  | Action | `add_to_collection` / `remove_from_collection` | Adjusts collection mappings safely. |
|  | Action | `generate_seo_and_tags_ai` | Triggers background generative intake for missing product metadata. |
|  | Action | `trigger_product_intake_job` | Initiates ingestion queues for incoming catalog batches. |
| **Pricing & Promos** | Query | `query_variants_by_sales_or_price` | Identifies variants via turnover velocity, pricing bands, and margins. |
|  | Action | `adjust_variant_prices` | Computes percentage/flat adjustments while strictly enforcing `min_price_floor`. |
|  | Action | `revert_price_snapshot` | Restores prior pricing states recorded in snapshot storage. |
|  | Action | `create_or_toggle_coupon` | Manages discount rules and usage parameters. |
| **Orders & Fulfilment** | Query | `query_orders` | Selects orders by approval flags, SLA overdue thresholds, NDR, and gift claims. |
|  | Action | `tag_order` | Adds operational operational metadata for fulfillment routing. |
|  | Action | `send_proof_reminder_to_customer` | Dispatches approval prompts via communication services. |
|  | Action | `escalate_ndr_alert` | Emits courier re-attempt tickets to operations channels. |
| **Support & Reviews** | Query | `query_open_support_escalations` | Monitors unanswered queues breaching response thresholds. |
|  | Query | `query_pending_reviews` | Lists unmoderated and flagged feedback submissions. |
|  | Query | `query_top_customers` | Aggregates lifetime value metrics and order frequencies. |
|  | Action | `send_support_sla_reminder` | Dispatches escalation notifications to designated support agents. |
|  | Action | `flag_spam_reviews` | Updates visibility states on high-confidence toxic entries. |
|  | Action | `draft_review_reply` | Generates context-aware template drafts for merchant review. |
|  | Action | `award_loyalty_points` | Appends reward balance increments to target customer profiles. |
| **Reports & Alerts** | Query | `aggregate_sales_kpis` | Aggregates Gross Merchandise Value, margins, average order values, and conversion rates. |
|  | Query | `aggregate_gift_finder_funnel` | Aggregates intake completion rates and product click-through metrics. |
|  | Query | `aggregate_support_metrics` | Measures First Response Time, Mean Time to Resolution, and open escalations. |
|  | Action | `send_admin_notification` | Appends in-app bell feed notifications. |
|  | Action | `send_telegram_summary` | Dispatches formatted markdown reports to configured bot channels. |
|  | Action | `send_email_digest` | Dispatches aggregated HTML summary reports to stakeholder lists. |

### Non-Bypassable Server Safety Guards

- **RBAC Parity:** Automation workflows resolve under the caller context. The runtime validates that `created_by` possesses explicit authorization for every constituent tool in the recipe.
- **Blast-Radius Circuit Breaker:** Any bulk data modification targeting more than 50 records triggers an automatic state halt (`awaiting_approval`). Mutative execution halts until a `super_admin` signs off via `/admin/automations` or authenticated Telegram callback.
- **State Snapshots & 1-Click Rollback:** Reversible bulk modifications require writing sequential state entries (`before_state` and `after_state`) to `admin_automation_snapshots` inside the transaction boundary.
- **FinOps Resource Guard:** Workflows executing generative steps check resource allocations in `ai_usage_ledger` against monthly organizational quotas prior to model execution.

## Step 3: Automations Control Hub (`/admin/automations`)

The control interface exposes administrative monitoring and configuration controls:

- **Lifecycle Management:** Global toggles (`ACTIVE` / `PAUSED`), trigger indicators (Schedule, Webhook, Database Event), and last-run execution outcomes.
- **Approval Pipeline:** Interface reviewing pending automated runs triggered by blast-radius tripwires (>50 records).
- **Execution Logs:** Granular visual tracing across step-by-step executions within `admin_automation_runs`, capturing durations, runtime parameters, and output states.
- **Audit & Rollback Controls:** Single-click atomic restoration reading historical snapshots from `admin_automation_snapshots` to revert batch mutations to their recorded prior state.
- **Execution Drivers:**
  - **Scheduled Cadence:** Managed via `pg_cron` polling at 5-minute intervals matching `trigger_type = 'schedule'`.
  - **Event Drivers:** Managed via transactional hooks for system events:
    - `order.paid`
    - `review.created`
    - `shipment.ndr`
    - `claim.expiring`
    - `support.escalated`

## Phase 5C Definition of Done (Gate Requirements)

- The persistent Admin Agent Bar is available across all desktop and mobile admin routes (`/admin/*`) and is entirely stripped from public customer bundles.
- Free-form natural-language prompts reliably trigger context-aware clarifying questions prior to compilation.
- Every automation compiles into an immutable Zod schema and generates an accurate read-only Dry-Run Preview against live data before execution or storage.
- Unregistered tools are rejected by the runner, updates affecting >50 rows pause for explicit confirmation, and reversible actions execute complete 1-Click Rollbacks successfully.
