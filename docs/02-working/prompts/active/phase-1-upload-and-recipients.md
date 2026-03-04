---
sync:
  type: doc
  layer: Document Signing
build:
  status: todo
  phase: 1
  priority: P0
  depends_on: []
  started_at: null
  completed_at: null
---

# Phase 1: Upload & Recipients

**Goal:** App scaffold with dual auth (Clerk for sender, token for signer), data schema, PDF upload to Supabase Storage, add recipients, document list with status filters, and document detail with PDF preview.

**PRD Reference:** `docs/01-planning/product-requirements/document-signing-prd.md` — Phase 1

---

## What to Build

### 1. Project Setup

Create a React + Vite + TypeScript + Tailwind app with dual authentication.

**Files:**
- `src/main.tsx` — Clerk provider wrapper (only wraps admin routes)
- `src/App.tsx` — Router with routes: `/`, `/documents/:id`, `/documents/:id/fields`, `/templates`, `/dashboard`, `/sign/:documentId/:recipientId` (public)
- `src/lib/api.ts` — Authenticated fetch helper for Commander Tables (Clerk token)
- `src/lib/publicApi.ts` — Token-based fetch helper for signer routes (access token from URL)
- `src/lib/storage.ts` — Supabase Storage helper for PDF uploads
- `src/lib/types.ts` — TypeScript interfaces for SigningDocument, SigningRecipient, SigningField, SigningEvent
- `src/lib/tokens.ts` — Token generation (crypto.randomUUID) and hashing (SHA-256) utilities
- `src/index.css` — Tailwind base + design tokens

**Auth pattern (Sender — Clerk):**
```typescript
import { useAuth } from '@clerk/clerk-react'

const { getToken } = useAuth()
const token = await getToken()

const res = await fetch(`${SUPABASE_URL}/functions/v1/commander-table-operations`, {
  method: 'POST',
  headers: {
    'Content-Type': 'application/json',
    'Authorization': `Bearer ${token}`,
  },
  body: JSON.stringify({ action: 'query', data: { table: 'signing_documents', filters: {} } }),
})
```

**Auth pattern (Signer — token-based):**
```typescript
// Signer opens: /sign/:documentId/:recipientId?token=abc123
// Token validated server-side against signing_recipients.access_token_hash
// Token stored in sessionStorage after first validation

const accessToken = new URLSearchParams(window.location.search).get('token')
// Store in sessionStorage for subsequent API calls
sessionStorage.setItem('signing_token', accessToken)

const res = await fetch(`${SUPABASE_URL}/functions/v1/commander-table-operations`, {
  method: 'POST',
  headers: {
    'Content-Type': 'application/json',
    'X-Signing-Token': accessToken,
    'X-Recipient-Id': recipientId,
  },
  body: JSON.stringify({ action: 'query', data: { table: 'signing_fields', filters: { document_id: documentId, recipient_id: recipientId } } }),
})
```

**Route structure:**
```
/ (admin)                         — Clerk auth — Document list
/documents/new (admin)            — Clerk auth — Upload + add recipients
/documents/:id (admin)            — Clerk auth — Document detail + audit trail
/documents/:id/fields (admin)     — Clerk auth — Field placement (Phase 2)
/templates (admin)                — Clerk auth — Template management (Phase 4)
/dashboard (admin)                — Clerk auth — Dashboard (Phase 4)
/sign/:documentId/:recipientId    — Token auth — Public signing page (Phase 2)
```

**Important:** The `/sign/*` routes must NOT be wrapped in Clerk providers. Use a route-level split:
```typescript
// App.tsx
<Routes>
  {/* Admin routes — wrapped in ClerkProvider */}
  <Route element={<AdminLayout />}>
    <Route path="/" element={<DocumentList />} />
    <Route path="/documents/new" element={<NewDocument />} />
    <Route path="/documents/:id" element={<DocumentDetail />} />
    <Route path="/documents/:id/fields" element={<FieldPlacement />} />
    <Route path="/templates" element={<TemplateList />} />
    <Route path="/dashboard" element={<Dashboard />} />
  </Route>

  {/* Public signing routes — NO Clerk, token auth only */}
  <Route path="/sign/:documentId/:recipientId" element={<SigningPage />} />
</Routes>
```

### 2. Database Schema

Create these tables in Commander Tables.

**signing_documents:**

| Column | Type | Required | Default | Notes |
|--------|------|----------|---------|-------|
| id | uuid | yes | gen_random_uuid() | PK |
| organization_id | text | yes | | Clerk org ID |
| title | text | yes | | Document title |
| description | text | no | null | Optional description |
| file_url | text | yes | | Original PDF URL in Supabase Storage |
| signed_file_url | text | no | null | Final signed PDF URL (filled after completion) |
| status | text | yes | 'draft' | draft, sent, partially_signed, completed, declined, expired |
| expires_at | timestamptz | no | null | When the document expires |
| created_by | text | yes | | Clerk user ID |
| sent_at | timestamptz | no | null | When document was sent for signing |
| completed_at | timestamptz | no | null | When all signatures were collected |
| created_at | timestamptz | yes | now() | |
| updated_at | timestamptz | yes | now() | |

**signing_recipients:**

| Column | Type | Required | Default | Notes |
|--------|------|----------|---------|-------|
| id | uuid | yes | gen_random_uuid() | PK |
| document_id | uuid | yes | | FK -> signing_documents |
| organization_id | text | yes | | Clerk org ID |
| name | text | yes | | Recipient's full name |
| email | text | yes | | Recipient's email |
| role | text | yes | 'signer' | signer, viewer, approver |
| signing_order | integer | yes | 1 | Sequential order (lower goes first) |
| status | text | yes | 'pending' | pending, sent, viewed, signed, declined |
| signed_at | timestamptz | no | null | When they signed |
| declined_reason | text | no | null | If declined, why |
| access_token_hash | text | yes | | SHA-256 hash of the access token |
| commander_contact_id | uuid | no | null | Link to Commander Contacts |
| created_at | timestamptz | yes | now() | |
| updated_at | timestamptz | yes | now() | |

**signing_fields** — Created in schema now, populated in Phase 2:

| Column | Type | Required | Default | Notes |
|--------|------|----------|---------|-------|
| id | uuid | yes | gen_random_uuid() | PK |
| document_id | uuid | yes | | FK -> signing_documents |
| recipient_id | uuid | yes | | FK -> signing_recipients |
| organization_id | text | yes | | Clerk org ID |
| field_type | text | yes | | signature, initials, date, text, checkbox |
| page_number | integer | yes | | 1-indexed page number |
| x_position | numeric | yes | | Percentage from left (0-100) |
| y_position | numeric | yes | | Percentage from top (0-100) |
| width | numeric | yes | | Percentage of page width |
| height | numeric | yes | | Percentage of page height |
| is_required | boolean | yes | true | |
| value | text | no | null | Filled when recipient completes the field |
| created_at | timestamptz | yes | now() | |
| updated_at | timestamptz | yes | now() | |

**signing_events** — Audit log:

| Column | Type | Required | Default | Notes |
|--------|------|----------|---------|-------|
| id | uuid | yes | gen_random_uuid() | PK |
| document_id | uuid | yes | | FK -> signing_documents |
| recipient_id | uuid | no | null | FK -> signing_recipients (null for document-level events) |
| organization_id | text | yes | | Clerk org ID |
| event_type | text | yes | | created, sent, viewed, signed, declined, expired, completed, downloaded |
| ip_address | text | no | null | |
| user_agent | text | no | null | |
| created_at | timestamptz | yes | now() | |

### 3. API Layer

Create service modules for each entity:

```
src/services/
├── documents.ts    — list, get, create, update, delete
├── recipients.ts   — list (by document), create, update, delete
├── fields.ts       — list (by document), create, update, delete, bulkCreate
├── events.ts       — list (by document), create
└── storage.ts      — uploadDocument, getDocumentUrl, deleteDocument
```

All table operations go through `commander-table-operations` edge function with the appropriate table name and action.

Document uploads use Supabase Storage:
```typescript
// Upload PDF to storage
const filePath = `${organizationId}/${documentId}/${file.name}`
const { data, error } = await supabase.storage
  .from('signing-documents')
  .upload(filePath, file, { upsert: true, contentType: 'application/pdf' })

// Get public URL
const { data: { publicUrl } } = supabase.storage
  .from('signing-documents')
  .getPublicUrl(filePath)
```

### 4. Document List (/)

The home page. A table of all documents with summary stats and quick actions.

**Summary bar at top:**
- Total documents (count)
- Awaiting signatures (count — status = sent or partially_signed)
- Completed this month (count)

**Table columns:**
- Title (clickable -> detail page)
- Status (badge: draft=grey, sent=indigo, partially_signed=yellow, completed=green, declined=red, expired=grey-strikethrough)
- Recipients (count: "2 of 3 signed" format)
- Created by (user name)
- Sent date (formatted, or "Not sent" for drafts)
- Expires (formatted date, or "No expiry")
- Created date (formatted)

**Filters:**
- Status dropdown (multi-select: draft, sent, partially_signed, completed, declined, expired)
- Date range picker (created date)
- Search by title

**Actions:**
- "New Document" button -> opens upload flow
- Click row -> navigate to document detail
- Delete button on drafts (confirmation dialog)

**Empty state:** "No documents yet. Upload your first document to get started." with "New Document" button.

### 5. Upload & Add Recipients (/documents/new)

A two-step page for creating a new signing document.

**Step 1: Upload Document**
- Large drag-and-drop zone: "Drop your PDF here or click to upload"
- Accept: application/pdf only
- Max file size: 25MB
- Show upload progress bar
- After upload: show PDF thumbnail preview (first page) and file name + size
- Title field (text input, required — auto-fill from filename without extension)
- Description field (textarea, optional)

**Step 2: Add Recipients**
- Recipients list (starts empty)
- "Add Recipient" button -> inline form or modal:
  - Name (text input, required)
  - Email (text input, required, validated)
  - Role (dropdown: Signer, Viewer, Approver — default Signer)
  - Signing Order (number input, default auto-increments: 1, 2, 3...)
- Each recipient shows as a row: name, email, role, order, colour dot (auto-assigned from a palette for field assignment later)
- Drag to reorder (updates signing_order values)
- Remove button per recipient
- "Save as Draft" button -> creates document with status=draft
- "Continue to Field Placement" button -> saves and navigates to `/documents/:id/fields` (Phase 2)

**Recipient colour palette (for field assignment in Phase 2):**
```
Recipient 1: #4F46E5 (Indigo)
Recipient 2: #059669 (Green)
Recipient 3: #D97706 (Yellow)
Recipient 4: #DC2626 (Red)
Recipient 5: #7C3AED (Violet)
Recipient 6: #0891B2 (Cyan)
```

### 6. Document Detail (/documents/:id)

Full view of a single document with status, recipients, and actions.

**Layout:**
- Header: title, status badge, created by, created date
- Left column (60%): PDF preview (using PDF.js — render first page with page navigation)
- Right column (40%): Document info + recipient list + actions

**PDF Preview:**
- Render using PDF.js (`pdfjs-dist` npm package)
- Page navigation: previous/next buttons, page indicator "Page 1 of 5"
- Zoom controls: fit width, zoom in/out
- Full-screen toggle

**Recipient list:**
- Each recipient: name, email, role badge, status badge
- Status badges: pending=grey, sent=indigo, viewed=blue, signed=green, declined=red
- Signed timestamp shown when status = signed
- Decline reason shown when status = declined

**Actions (based on document status):**
- Draft: "Place Fields" (-> field placement), "Send" (if has recipients + fields), "Delete"
- Sent: "Resend" (resend to pending recipients), "Cancel" (-> set all to expired)
- Partially Signed: "Resend" (to remaining recipients), "Cancel"
- Completed: "Download Original", "Download Signed PDF"
- Declined/Expired: "Duplicate" (create new document with same PDF and recipients)

**Send button logic:**
When the sender clicks "Send":
1. Validate: at least one recipient with role=signer, and at least one field assigned per signer
2. For each recipient: generate a secure access token (`crypto.randomUUID()`), hash it (SHA-256), store hash in `signing_recipients.access_token_hash`
3. Update document status to `sent`, set `sent_at`
4. Update all recipient statuses to `sent`
5. Log `sent` event in signing_events for the document and each recipient
6. (Placeholder for Phase 3) Send email to each recipient with the signing link: `/sign/:documentId/:recipientId?token=<unhashed-token>`
7. For sequential signing: only send to recipients where signing_order = the minimum order value. Others stay as `pending` until it's their turn.

### 7. Design Tokens

Use a clean, professional design appropriate for legal/signing context:

- Font: `Geist` (load from Google Fonts)
- Primary: `#4F46E5` (Indigo) — primary buttons, links, active states
- Background: `#FFFFFF` (white) — page background
- Surface: `#F9FAFB` (off-white) — card backgrounds, table rows
- Text: `#111827` (near-black)
- Text Muted: `#6B7280` (grey)
- Green: `#059669` — signed/completed status
- Yellow: `#D97706` — pending/waiting/partially signed status
- Red: `#DC2626` — declined/expired status, destructive actions
- Indigo: `#4F46E5` — sent status, primary actions
- Border: `#E5E7EB`
- Cards: white, `border-radius: 12px`, subtle shadow
- Spacing: 8px base grid

---

## Acceptance Criteria

- [ ] App loads with Clerk auth for admin routes (sign-in required)
- [ ] Public signing route (`/sign/*`) works WITHOUT Clerk (no redirect to login)
- [ ] Document list shows all documents with correct columns
- [ ] Status badges display with correct colors
- [ ] Search by title works
- [ ] Filters work: status, date range
- [ ] "New Document" flow: upload PDF to Supabase Storage
- [ ] PDF preview renders using PDF.js with page navigation
- [ ] Title auto-fills from filename
- [ ] Add recipients: name, email, role, signing order
- [ ] Recipient colour dots assigned from palette
- [ ] Drag to reorder recipients
- [ ] Document detail shows PDF preview + recipient list + status
- [ ] Send button generates access tokens, hashes them, stores hashes
- [ ] Send button updates document and recipient statuses
- [ ] Send button logs events in signing_events
- [ ] Sequential signing: only first-order recipients get "sent" status
- [ ] Delete works for draft documents with confirmation dialog
- [ ] Empty state for document list
- [ ] Responsive layout (table scrolls on mobile)
