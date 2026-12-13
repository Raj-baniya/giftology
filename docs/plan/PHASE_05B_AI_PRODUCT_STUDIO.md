# PHASE 5B: AI PRODUCT STUDIO & AUTO-LISTING AUTOMATION (/admin/catalog/auto-list)

Prerequisite: Phase 5A approved. Referenced Context: 00_MASTER_CONTEXT.md. Target Route: `/admin/catalog/auto-list`.

## Objective

Eliminate manual catalog entry by embedding an end-to-end AI Product Studio and Auto-Lister inside the Admin Control Center. Operations and merchandising staff upload raw smartphone photos or bulk asset batches; the system enforces zero-duplicate pre-flight guards, removes and replaces backgrounds to match Giftology's standardized 4:5 editorial aesthetic, auto-populates all Giftology 2.0 taxonomy fields using live database constraints, strictly enforces a zero-guessing price policy, defaults inventory to always-available stock, and routes products through a fast Draft-first human approval workbench before executing atomic database commits.

## Architecture & System Flow

| Stage | Execution Environment | Primary Input | Core Responsibility | Cost / Tokens |
| --- | --- | --- | --- | --- |
| Step 1: Intake & Guard | Client / PostgREST RPC | Raw files (.jpg, .png, .webp), optional CSV | Magic bytes validation, SHA-256 deduplication, intake queue staging | 0 Tokens / $0.00 |
| Step 2: Editorial Studio | WebAssembly / Edge API | Validated source images | Background removal, contact shadow generation, 4:5 canvas, Ken Burns MP4 | $0 (Local) or FinOps Cap (API) |
| Step 3: Vision Scanner | Edge Function (`vision-scan-product`) | 4:5 studio image, live DB categories & tags | Strict Zod JSON schema inference, zero-price-guessing guard, hamper/custom flags | Vision Model Inference |
| Step 4: Workbench & Publish | Admin UI / Transactional RPC | Draft intake records | Side-by-side verification, interactive tag editor, atomic table commit | 0 Tokens / RPC Execution |

## Step 1: Intake, Pre-Flight Validation & Zero-Duplicate Guard (0 LLM Tokens)

The intake zone operates as an intelligent client-side validation boundary ensuring non-viable or redundant media never triggers downstream processing or incurs API billing.

### Flexible Input Formats

- Single-Photo Product: Direct drop of `Ceramic_Mug_499.jpg` immediately resolves to a single product card draft.
- Multi-Photo Product (2–4 Angles): Nested folder uploads (e.g., `Birthday_Hamper_1299/front.jpg`, `inside.jpg`) parse as unified product entities. Alternatively, loose files dropped into the zone can be grouped interactively via drag-and-drop into product containers.
- Optional Price/SKU Manifest: Users may supply a companion CSV or XLSX sheet mapping `filename`, `folder_name`, or `sku` to `price`, `compare_at_price`, `sku`, and `weight_grams`.

### Zero-Token Pre-Flight Checks

1. Magic Byte Inspection: Inspect file headers in-browser to confirm valid `image/jpeg`, `image/png`, or `image/webp` structures. Immediate client-side rejection of zero-byte assets, corrupted payloads, or images with dimensions lower than 600px along either axis.
2. Hash Deduplication: Calculate client-side SHA-256 hashes per image. Execute the PostgREST RPC function `check_duplicate_intake_hashes(text[])` against `product_intake_items.source_hashes`. If an identical hash exists, block file processing immediately and surface a direct link to the matching live or draft catalog record.

### Run Configuration Panel ("Ask Owner First")

- Image Processing Mode:
  - Free Local Studio ($0): Default mode optimized for printed, engraved, monogrammed, and branded items where AI generation models risk altering legible typography or core product geometry.
  - AI Editorial Studio (API): Server-side lifestyle generation using contextual backdrops. Execution is gated behind a monthly budget ceiling tracked via `ai_usage_ledger`.
  - Keep Original Photos: Retains authentic studio lighting while applying 4:5 canvas padding and tonal balance only.
- Backdrop Presets:
  - Warm Alabaster (`#FAF8F5`) — Giftology Standard
  - Crisp Studio White (`#FFFFFF`)
  - Soft Linen (`#F2ECE4`)
- Optional Showcase Video: Multi-asset animation toggle offering durations of `Off`, `5s`, `8s`, `10s`, or `15s`.

## Step 2: Dual-Mode 4:5 Editorial Studio & Optional Animated Video

All finalized product imagery must standardize to 1200 x 1500 px (4:5 portrait aspect ratio) WebP and high-grade JPEG formats to maintain Giftology 2.0 design uniformity with zero Cumulative Layout Shift (CLS).

### Mode 1 — Free Local Studio ($0 Processing Cost)

- Segmentation: Client-side background removal executed in-browser via WebGPU/WASM (`@imgly/background-removal`), falling back to a dedicated local/VPS worker running `rembg` if browser WebGPU support is unavailable.
- Canvas Compositing: Centered subject alignment maintaining a mandatory 12% outer safe margin. Performs automatic luminance and contrast normalization, applying a mathematically generated, multi-stop elliptical radial gradient beneath the base to simulate a grounded contact shadow.
- Single-to-Multi View Generation: If only one raw photo is supplied, the local pipeline automatically constructs three standard catalog views:
  1. Centered Hero Shot: Full product silhouette with grounded contact shadow.
  2. High-Res Macro Detail Crop: 1.6x anchored zoom on center/texture highlights.
  3. Framed Gift Showcase: 0.85x scale on the chosen backdrop, balanced with soft contextual framing.
  - For multi-photo uploads (2–4 raw angles), identical backdrop harmonization and shadow models are applied uniformly across all assets.

### Mode 2 — AI Editorial Studio (Edge Function: `studio-generate-views`)

- Invokes a server-side Image Edit API with strict mask retention protocols to preserve core product geometry, engraved patterns, brand logos, and legible typography.
- Validates available monthly quota in `ai_usage_ledger` prior to dispatch. If the FinOps ceiling is exceeded, the request degrades to Mode 1 (Free Local Studio) and notifies the operator.

### Optional Animated Product Video ($0 Render Pipeline)

- Takes the 3 generated 4:5 studio stills and generates a lightweight showcase video.
- Applies an in-browser Ken Burns pan/zoom transformation (0.5s crossfades between keyframes).
- Encodes via `ffmpeg.wasm` (or an optional local worker) into universal MP4 (`yuv420p` profile) and uploads directly to storage, writing the resulting URL to `products.showcase_video_url`.

## Step 3: Giftology-Aware Vision Scanner (Edge Function: `vision-scan-product`)

Sends the standardized 4:5 studio image alongside live database taxonomy tables directly to a multimodal vision model governed by strict Zod schema constraints.

### Populated Fields

- Catalog Identity: `title`, `slug`, `short_description`, `long_description`, `bullet_points` (array).
- Taxonomy Mapping: Exact foreign keys for `category_id` and `subcategory_id` mapped against live database rows. Hallucinated IDs are rejected.
- Gift Discovery Attributes: Array of `gift_tag_slugs` accompanied by an assigned `relevance_weight` (integer scale 1–10); array of `suggested_collection_slugs`.
- Operational Attributes: `is_personalizable` (boolean), `personalization_schema` (JSON form configuration when true), `is_hamper_eligible` (boolean), and structured `dimensions_care` specifications.
- Variants & Metadata: Suggested variant structures (`variants`), `seo_title`, and `seo_description`.

### Zero-Guessing Price Rule & Always-Available Stock Default

- Absolute Pricing Guard: Product price is parsed solely from the attached CSV/XLSX sheet or an explicit filename pattern (e.g., `Heart_Mug_499.jpg` -> `499`). Under no circumstances may the multimodal model invent, extrapolate, or suggest INR currency values. If pricing data is absent, the engine must return `price: null` and mark the draft record with `review_status = 'needs_input'`.
- Always-Available Stock Rule: Because Giftology operates on an on-demand and make-to-order inventory architecture, the system never prompts for or requires `stock_quantity`. Every auto-listed product variant is automatically configured with:
  - `is_available = true`
  - `track_inventory = false`

## Step 4: Review Workbench & Atomic Publish

The auto-list workbench (`/admin/catalog/auto-list/:jobId`) provides an ergonomic, side-by-side interface enabling staff to rapidly verify, adjust, and commit ingested batches.

### Workbench User Interface

- Left Pane (Visual Canvas & Media Strip):
  - Displays Before (Raw Intake) vs. After (Standardized 4:5 Studio View).
  - Draggable media strip to reorder the primary hero view, delete individual angles, preview the MP4 showcase video, or trigger single-asset regeneration.
- Right Pane (Giftology Form Controls):
  - Prominently highlights missing fields (such as missing pricing outlined in high-contrast red).
  - Interactive tag chips for live taxonomy adjustment, Gift Finder relationship weights, and personalization toggle configurations.
  - Real-time Google Search result snippet rendering the generated SEO metadata.
- Action Bar:
  - `Save as Draft` (Default persistent action; requires minimal validation).
  - `Publish Live` (Enabled strictly when valid pricing and verified taxonomy foreign keys are present).
  - `Regenerate Images` (Re-runs studio composition).
  - `Skip` / `Archive` (Removes item from current intake batch).
  - `Approve All Ready as Draft` (Batch commits all validated items in the job queue).

### Atomic Commit RPC (`commit_intake_item_to_catalog`)

All catalog publishing operations execute within a singular database transaction to prevent orphan records or inconsistent state:

1. Insert into `products` (containing validated title, slug, descriptions, dimensions, care details, hamper eligibility, and showcase video reference).
2. Insert into `product_variants` (enforcing `is_available = true`, `track_inventory = false`, along with verified price values).
3. Insert relational rows into `product_gift_tags` (including assigned weights) and `collection_products`.
4. Persist an immutable SHA-256 `audit_receipt` linking source files, model parameters, and operator identity to prevent ingestion loops.
5. Record an operational entry in `admin_activity_logs`.

## Phase 5B Definition of Done (Gate)

- Deduplication: Duplicate images are halted at pre-flight using client-side SHA-256 verification via `check_duplicate_intake_hashes`, consuming exactly 0 AI tokens.
- Visual Quality: Free Local Studio generates 1200x1500 px (4:5) studio outputs on `#FAF8F5` or `#FFFFFF` backdrops with soft contact shadows and zero distortion of typography, logos, or geometric details.
- Schema Precision: Multimodal scanner accurately populates existing live taxonomy keys and Gift Finder tags without generating unmapped entries.
- Pricing Integrity: Missing prices strictly default to `null` with `review_status = 'needs_input'`. No synthetic price values are ever generated.
- Inventory Defaults: Products publish without prompting for inventory balances, writing `is_available = true` and `track_inventory = false` across all variant records.
- Transactional Safety: Executing `commit_intake_item_to_catalog` atomically writes all product, variant, tag, and collection records, terminating with a logged `audit_receipt` and corresponding `admin_activity_logs` entry.
