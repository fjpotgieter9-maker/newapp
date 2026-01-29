# SPEC-2-Photo Inventory App

## Background

**Assumptions (partially confirmed):**
- **Purpose:** A simple app to capture and track inventory items with **photos**, quantities, and storage **locations**; fast add + easy search.
- **Users/Roles:** **Owner/Admin** (manages everything) and **Staff** (add/update items).
- **Platforms:** **Mobile only** (iOS/Android). **(Confirmed)**
- **Experience:** **Offline‑first** capture with background sync; batch add; barcode/QR scan, and one-tap photo capture. **(Confirmed)**
- **Data Model:** Items, Categories, Locations, Suppliers, Stock Movements; each item can have **multiple photos**.
- **Backend:** **Supabase** (Postgres + Row Level Security) and Supabase Storage for photos; CDN-backed delivery.
- **Tenancy:** Single organization per workspace (can support multiple workspaces per account later).
- **Scale target:** Up to ~50k items, 1–2 TB of photos, teams of 1–50 users.
- **Compliance:** Basic privacy (GDPR-friendly), no regulated data.

**Why this now:** You need quick, reliable inventory capture with photos to replace spreadsheets and camera rolls; reduce lost stock and improve audits.

> Please review & confirm or correct the assumptions above. Once confirmed, I’ll lock the Background and move to **Requirements**.



## Requirements

**MoSCoW Prioritization**

**Must Have**
- Create, edit, delete **inventory items** (name, SKU/code, description, quantity, unit, location).
- Capture **multiple photos per item** (camera or gallery). Local thumbnail generation; upload original + thumbnail.
- **Offline-first** local storage (e.g., on-device SQLite) with queued background **sync** and retry.
- **Search & filter offline** by name/SKU/category/location.
- **Barcode/QR scanning** to add/find items quickly (single and continuous scan modes). *(Assumed yes)*
- **Stock movements** (adjust in/out with reason codes) and per-item **activity log**; timestamps captured offline and reconciled at sync.
- **Basic roles**: Owner/Admin vs Staff (Staff cannot delete items or export by default).
- **Authentication** (email + device passcode/biometrics app lock). Session persists offline.
- **CSV export** for items and movements via mobile share sheet.
- **Image handling**: client-side compression, max size per photo, and automatic **thumbnails**; background uploads over Wi‑Fi/cellular with pause/resume.
- **Security**: TLS in transit; OS-level encryption at rest; minimal **audit trail** (who/when for creates/updates/deletes) after sync.
- **Easy Print (OS)**: Generate **print-ready PDFs** for item detail and inventory summary; print via iOS **AirPrint** / Android **Print** framework; also share as PDF.

**Should Have**
- **Categories/Tags**; **Locations** hierarchy (Site > Area > Bin).
- **Low‑stock thresholds** per item with optional push notification.
- **Bulk add** mode with continuous scan + one-tap photo.
- **Suppliers** and simple purchase price tracking.
- **CSV import** to seed items; duplicate detection by SKU/barcode.
- **Soft delete** with restore window.
- **Custom attributes** (key/value pairs) per item.
- **Thermal label printing** (Bluetooth) for **single** and **batch** labels with QR/Barcode (SKU); common sizes 2"×1" and 3"×1"; target **Zebra ZPL** / **Brother** compatible.

**Could Have**
- **OCR** from photos/labels to auto-fill name/SKU.
- **AI auto-tagging** for images; similar-item suggestions.
- **Bluetooth scanner** support.
- **Multi-language** UI.
- **Photo versioning** and annotations (draw/mark-up).
- **Read‑only share** (temporary link) for auditors.

**Won't Have (MVP)**
- Web dashboard and advanced analytics (future phase).
- Complex procurement (POs, suppliers onboarding), costing, or ERP integrations.
- Enterprise SSO and granular RBAC beyond two roles.
- Manual conflict resolution UI (MVP uses **last‑write‑wins** during sync).



## Method

### High-Level Architecture (MVP)
- **Client:** React Native (Expo) mobile app (iOS/Android). Key modules: camera, barcode scan, offline DB, print/PDF, background sync queue.
- **Local Store:** On-device **SQLite** (expo-sqlite) with a thin data layer; images cached in app storage with generated thumbnails.
- **Backend:** **Supabase** (Postgres + RLS, Auth, Storage). HTTP/WS access via Supabase client. File uploads to Storage.
- **Sync:** Bi-directional, table-based **last-write-wins** (LWW) using `updated_at` (server time) + `device_id`. Batched upserts; soft-deletes via `deleted_at`.
- **Images:** Stored in Supabase Storage bucket `item-photos/<workspace_id>/<item_id>/<photo_id>`. Uploads use **TUS** resumable protocol.
- **Printing:** PDF generation from HTML templates in-app; prints via iOS **AirPrint** / Android **Print Framework**. Thermal label printing via Zebra/Brother in Phase 2.

```plantuml
@startuml
skinparam componentStyle rectangle

package "Mobile App (RN/Expo)" {
  [UI Screens]
Items, Scanner, Item Detail, Movements, Settings
  [Camera Module]
VisionCamera
  [Barcode Module]
Scanner
  [Local DB]
SQLite
  [Sync Queue]
Job worker
  [PDF/Print]
HTML->PDF
  [Image Proc]
compress, thumbnail
}

package "Supabase" {
  [Auth]
  [Postgres]
RLS policies
  [Storage]
item-photos bucket
  [Edge Functions]
webhooks, batch endpoints
}

[UI Screens] --> [Local DB]
[Camera Module] --> [Image Proc] --> [Local DB]
[Barcode Module] --> [UI Screens]
[Sync Queue] --> [Postgres]
[Sync Queue] --> [Storage]
[PDF/Print] --> [UI Screens]
[Auth] <.. [Mobile App (RN/Expo)]
[Postgres] <..> [Storage]
@enduml
```

### Data Model (shared local + remote)
```sql
-- Core
create table workspaces (
  id uuid primary key default gen_random_uuid(),
  name text not null,
  owner_user_id uuid not null,
  created_at timestamptz default now()
);

create table items (
  id uuid primary key default gen_random_uuid(),
  workspace_id uuid not null references workspaces(id) on delete cascade,
  sku text,                    -- unique per workspace when not null
  name text not null,
  description text,
  category_id uuid,
  location_id uuid,
  quantity numeric not null default 0,
  unit text default 'ea',
  low_stock_threshold numeric,
  deleted_at timestamptz,
  created_at timestamptz not null default now(),
  updated_at timestamptz not null default now(),
  updated_by uuid
);
create unique index on items(workspace_id, sku) where sku is not null and deleted_at is null;

create table item_photos (
  id uuid primary key default gen_random_uuid(),
  item_id uuid not null references items(id) on delete cascade,
  workspace_id uuid not null,
  path text not null,          -- storage path
  width int, height int,
  bytes int,
  is_primary boolean default false,
  created_at timestamptz default now(),
  updated_at timestamptz default now(),
  deleted_at timestamptz
);

create table locations (
  id uuid primary key default gen_random_uuid(),
  workspace_id uuid not null,
  parent_id uuid references locations(id),
  code text,                   -- e.g., A-01-03
  name text not null
);

create table categories (
  id uuid primary key default gen_random_uuid(),
  workspace_id uuid not null,
  name text not null
);

create table stock_movements (
  id uuid primary key default gen_random_uuid(),
  item_id uuid not null references items(id) on delete cascade,
  workspace_id uuid not null,
  qty_change numeric not null, -- +in, -out
  reason text not null,        -- receive, count-adjust, damaged, etc.
  note text,
  device_id text,
  created_by uuid,
  created_at timestamptz default now()
);

-- Optional
create table suppliers (
  id uuid primary key default gen_random_uuid(),
  workspace_id uuid not null,
  name text not null,
  contact jsonb
);

-- Sync helper
create table device_cursors (
  device_id text primary key,
  workspace_id uuid not null,
  last_synced_at timestamptz
);
```

**RLS policy sketch**
- Enable RLS on all tables; policy: users can access rows where `workspace_id in (select workspace_id from memberships where user_id = auth.uid())`.
- Use `updated_at = now()` via DB trigger on updates for consistent LWW.

### Local (SQLite) schema (mirrors remote)
- Tables mirror Postgres with snake_case columns and an extra `dirty int` and `op text` ("upsert"|"delete").
- `sync_queue` table: `{ id, table, row_id, op, payload_json, retry_count, last_error }`.

### Sync Algorithm (LWW)
1. **Outbound:** On create/update/delete offline, write row + `op` to `sync_queue`. A worker batches by table and calls Supabase `upsert`/rpc. On success, mark clean.
2. **Inbound:** Periodically fetch changed rows `where updated_at > device_cursors.last_synced_at` per table, apply locally.
3. **Conflicts:** If local `updated_at` < remote `updated_at`, accept remote; else push local. Soft-deletes win over updates if timestamps equal.
4. **Resilience:** Exponential backoff; pause on metered/low battery per OS hints. Resume uploads via **TUS**.

### Client Modules & Libraries (RN)
- **Camera & Scan:** `react-native-vision-camera` + barcode plug-in; fall back to native barcode APIs if needed.
- **Local DB:** `expo-sqlite` (or `react-native-sqlite-storage` if bare workflow).
- **State:** Redux Toolkit or Zustand; React Query for sync orchestration.
- **Images:** `expo-image-manipulator` for resize/compress; store temp files; upload to Supabase Storage.
- **Printing (PDF):** `expo-print` to render HTML templates to PDF; share via OS sheet.
- **Auth:** Supabase Auth (email+password/magic link). Secure tokens in `expo-secure-store`.
- **Background tasks:** simple in-app worker plus resume on app focus; (Phase 2: native background upload if needed).

### Printing Details
- **Page PDFs (MVP):** Render responsive HTML templates (Item Sheet, Inventory Summary). Generate via `Print.printAsync` → open OS print dialog or save as PDF.
- **Label Printing (Phase 2):** Provide ZPL/DYMO/Brother templates. Implement brand SDK bridges and a simple label designer (size, fields, QR/SKU). For non-supported printers, generate a PDF label sheet.

### Image Pipeline
```
Capture → compress (target ~1600px long edge, JPEG 75) → write temp → create 400px thumbnail → enqueue TUS upload(s) → on success save Storage path → update item_photos
```

### Screens (MVP)
- Items List (search/filter, low-stock chips), Add Item (camera first), Item Detail (gallery, movements), Scanner (continuous), Adjust Stock, Exports & Print, Settings.

### Example ER Diagram
```plantuml
@startuml
entity Workspace { id uuid PK; name }
entity Item { id uuid PK; workspace_id FK; sku; name; qty; unit; low_stock_threshold; updated_at; deleted_at }
entity Photo { id uuid PK; item_id FK; path; is_primary }
entity Location { id uuid PK; workspace_id FK; parent_id; name }
entity Category { id uuid PK; workspace_id FK; name }
entity Movement { id uuid PK; item_id FK; qty_change; reason; created_at }

Workspace ||--o{ Item
Item ||--o{ Photo
Workspace ||--o{ Location
Workspace ||--o{ Category
Item ||--o{ Movement
@enduml
```

### API Endpoints / RPC (Supabase)
- `POST /rest/v1/items` upsert with `prefer: resolution=merge-duplicates` (via Supabase client).
- RPC `batch_upsert(table text, rows jsonb)` (Edge Function) to reduce round trips.
- Signed URL policy for private images; client reads via signed URLs caching.

### Security & Privacy
- RLS everywhere; least privilege. Audit via triggers to `audit_log` (user, table, op, row_id).
- Tokens held in secure storage; app passcode/biometrics optional lock.
- PII minimal; photos only of inventory.

