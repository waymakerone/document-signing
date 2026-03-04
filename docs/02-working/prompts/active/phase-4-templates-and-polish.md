---
sync:
  type: doc
  layer: Document Signing
build:
  status: todo
  phase: 4
  priority: P0
  depends_on: ["phase-3-signed-pdf-and-audit"]
  started_at: null
  completed_at: null
---

# Phase 4: Templates & Polish

**Goal:** Reusable document templates (save field layout, create from template), bulk send, expiry and auto-reminders, decline flow, dashboard with metrics, and mobile-responsive signing.

**PRD Reference:** `docs/01-planning/product-requirements/document-signing-prd.md` — Phase 4

---

## What to Build

### 1. Document Templates

Save a document's field layout as a reusable template, so the same contract format can be sent to different recipients without re-placing fields each time.

**Data model addition — add fields to signing_documents or a new table:**

Option: use signing_documents itself with a `is_template` flag:
- `is_template` (boolean, default false) — added to signing_documents
- `template_name` (text, nullable) — friendly name for the template

Templates store the original PDF and all field positions, but clear recipient-specific data (recipient_id on fields becomes a placeholder like "Signer 1", "Signer 2").

**Save as Template flow:**
1. On a completed or draft document with fields placed, show "Save as Template" button
2. Modal: template name (text input, required)
3. On save:
   a. Create a new signing_documents record with `is_template: true`, `status: 'draft'`, `template_name`
   b. Copy the PDF reference (same file_url — don't duplicate the file)
   c. Copy all signing_fields, but replace `recipient_id` with a placeholder index (store as `template_signer_1`, `template_signer_2`, etc. matching the original recipient order)
   d. Do NOT copy recipients — those are added fresh each time

**Create from Template flow:**
1. On the templates page (`/templates`), click "Use Template" on a template
2. Modal: shows template name + PDF preview + number of signer slots
3. "Create Document" button
4. Creates a new document from the template:
   a. New signing_documents record (not a template) with the same file_url
   b. Redirect to `/documents/new` flow but skip the upload step (PDF already set)
   c. Step 2 (Add Recipients): show "Signer 1", "Signer 2" placeholders that map to field assignments
   d. User fills in actual names and emails for each placeholder
5. After recipients are added, fields automatically map: all fields with `template_signer_1` get assigned to Recipient 1, etc.
6. User can still modify fields on the field placement page if needed

**Templates page (`/templates`):**
- Grid of template cards: template name, PDF thumbnail (first page), field count, signer slot count, last used date
- Actions: "Use Template", "Edit" (opens field placement), "Delete"
- "Save as Template" button from document detail page
- Empty state: "No templates yet. Create a document and save it as a template."

### 2. Bulk Send

Send the same document to multiple individual signers, each getting their own independent copy.

**Bulk send flow:**
1. On a document or template, "Bulk Send" button
2. Modal: "Send to multiple people — each person gets their own copy to sign"
3. Add recipients list:
   - Manual entry: name + email rows (add multiple)
   - Or paste a CSV: "Name, Email" format (one per line)
   - Or import from Commander Contacts (if available)
4. Each recipient gets:
   - Their own signing_documents record (cloned from original)
   - Their own signing_recipients record (as the sole signer)
   - Their own copy of signing_fields (from the original/template)
   - Their own signing link
5. Bulk send summary: "Send [Title] to [X] recipients?" with list
6. On confirm: create all records, send all emails

**Bulk send tracking:**
- A grouping concept: `bulk_send_id` field on signing_documents (nullable uuid)
- All documents from the same bulk send share the same `bulk_send_id`
- On the document list, show a "Bulk" badge and group indicator
- Filter by bulk send to see all copies

### 3. Expiry & Reminders

Documents can expire after a set number of days, and auto-reminders can be sent to pending signers.

**Expiry settings (on send):**
- When sending a document, optional "Expires in" setting:
  - Dropdown: 7 days, 14 days, 30 days, 60 days, 90 days, Custom
  - Sets `signing_documents.expires_at` accordingly
  - Default: no expiry (null)

**Expiry logic:**
- On app load (or document list load), check for documents where `expires_at < now()` and `status` is `sent` or `partially_signed`
- Auto-update status to `expired`
- Update all pending/sent recipients to `expired` status
- Log `expired` event in signing_events
- Notify sender: "[Title] has expired — [X] of [Y] recipients had not signed"

**Auto-reminder emails:**
- On send, optional "Remind every" setting:
  - Dropdown: 3 days, 5 days, 7 days, Never
  - Store as `reminder_interval_days` on signing_documents (or in a settings jsonb)
- Reminder check on app load:
  - For each document with `status = sent` or `partially_signed` and a reminder interval:
  - For each recipient with `status = sent` or `viewed` (not signed):
  - If last reminder (or send date) was more than `reminder_interval_days` ago:
  - Send reminder email
  - Log `reminder_sent` event (add to event types)
- Reminder email: "Reminder: [Title] is waiting for your signature. [Signing Link]"

### 4. Decline Flow

Allow signers to decline a document with a required reason.

**Decline button on signing page:**
- "Decline" link in the bottom bar (styled as a text link, not prominent)
- Clicking opens a modal: "Why are you declining this document?"
  - Reason text area (required, min 10 characters)
  - "Confirm Decline" button (red)
  - "Cancel" button
- On decline:
  1. Update recipient status to `declined`, set `declined_reason`
  2. Log `declined` event with the reason
  3. Recalculate document status (may become `declined`)
  4. Notify sender: "[Recipient Name] declined [Title] — Reason: [text]"
  5. Show confirmation: "You have declined this document. The sender has been notified."

**Sender actions after decline:**
- Document detail shows the decline reason
- "Resend" button to generate a new token and resend (resets recipient status to `sent`)
- "Duplicate" button to create a new document from this one (if changes are needed)

### 5. Dashboard (/dashboard)

A summary view pulling together all signing data.

**Layout — grid of cards:**

**Row 1: Key Metrics (4 cards)**
- Total Documents (count, all statuses)
- Awaiting Signatures (count — status = sent or partially_signed)
- Completed This Month (count)
- Average Completion Time (time from sent to completed, formatted as "2.3 days")

**Row 2: Charts (2 cards, equal width)**
- Documents by Status (donut chart):
  - Draft (grey), Sent (indigo), Partially Signed (yellow), Completed (green), Declined (red), Expired (grey-dark)
  - Center text: total document count
  - Click slice to filter document list
- Completion Trend (bar chart, last 6 months):
  - X-axis: month labels
  - Y-axis: document count
  - Stacked: completed (green) vs expired/declined (red)

**Row 3: Activity (2 cards)**
- Pending Signatures: list of recipients who haven't signed yet, sorted by oldest first
  - Recipient name, document title, days waiting, "Resend" button
- Recent Activity: last 10 events across all documents
  - Event icon + description + timestamp (same format as audit trail)

**Row 4: Quick Actions**
- "New Document" button
- "Use Template" dropdown (if templates exist)
- "View All Documents" link

**Charts library:** Use `recharts` (consistent with other blueprints)

### 6. Mobile-Responsive Signing

The signing page MUST work well on mobile devices. Signers will often open the email link on their phone.

**Mobile signing page (< 768px):**
- Full-width PDF viewer
- Pinch-to-zoom on PDF
- Fields shown as tappable buttons overlaid on the PDF
- Tap a field to interact (same as click on desktop)
- Bottom sheet instead of modal for signature capture

**Mobile signature capture:**
- Full-screen overlay (not a centered modal)
- Canvas takes full screen width, 200px height
- Large "Clear" and "Apply" buttons below the canvas
- Tab bar at top: "Draw" | "Type"
- Touch drawing with smooth curves
- Typed signature: full-width input, large preview below

**Mobile field placement (admin):**
- Note: field placement on mobile is secondary — most admins will use desktop
- But it should not break: stack sidebar below the PDF, scrollable
- Fields are tappable to select, long-press to drag

**Responsive breakpoints:**
```css
/* Mobile: < 768px */
/* Tablet: 768px - 1024px */
/* Desktop: > 1024px */
```

**Key mobile considerations:**
- PDF page navigation: swipe left/right between pages
- Signature canvas: prevent page scroll while drawing (touch-action: none)
- Progress bar: simplified to text "2/4 fields" on mobile
- Confirmation page: centered, large checkmark, large text

### 7. Final Polish

- [ ] Loading skeletons for all data-fetching views
- [ ] Error boundaries with friendly error messages
- [ ] Toast notifications for all actions (sent, signed, completed, declined, etc.)
- [ ] Empty states for all views (no documents, no templates, no activity)
- [ ] URL-based filters (document list filters in query params)
- [ ] Keyboard shortcuts: Cmd+N (new document)
- [ ] PDF loading indicator (spinner while PDF.js renders)
- [ ] Field placement undo: Cmd+Z to undo last field action
- [ ] waymaker.config.ts manifest for Host Schema
- [ ] Deploy-ready configuration
- [ ] Verify complete flow end-to-end:
  1. Upload PDF
  2. Add 2 recipients (sequential signing)
  3. Place signature + date fields for each
  4. Send for signing
  5. Signer 1 opens link, signs, submits
  6. Signer 2 receives notification, opens link, signs, submits
  7. Signed PDF generated
  8. Audit trail complete
  9. Download signed PDF

---

## Acceptance Criteria

- [ ] Save as Template creates a template with field layout preserved
- [ ] Templates page shows all templates with PDF thumbnails
- [ ] Create from Template pre-fills PDF and field positions
- [ ] Template signer placeholders map to actual recipients
- [ ] Bulk send creates independent copies for each recipient
- [ ] CSV paste works for bulk recipient entry
- [ ] Bulk send documents share a bulk_send_id
- [ ] Expiry setting available when sending (7/14/30/60/90/custom days)
- [ ] Expired documents auto-update status on load
- [ ] Expiry notification sent to sender
- [ ] Auto-reminder emails sent at configured interval
- [ ] Reminder respects "never" setting (no reminders)
- [ ] Decline button on signing page opens reason modal
- [ ] Decline requires reason (min 10 characters)
- [ ] Declined status shown on document detail with reason
- [ ] Sender notified of decline
- [ ] Dashboard loads with 4 metric cards
- [ ] Donut chart shows documents by status with correct colours
- [ ] Bar chart shows completion trend over 6 months
- [ ] Pending signatures list shows waiting recipients
- [ ] Recent activity shows last 10 events
- [ ] Quick actions work (new document, use template)
- [ ] Mobile signing page: full-width PDF, tappable fields
- [ ] Mobile signature capture: full-screen canvas, touch drawing
- [ ] Mobile: typed signature with font selection
- [ ] Mobile: pinch-to-zoom on PDF
- [ ] Mobile: swipe page navigation
- [ ] Mobile: canvas prevents page scroll during drawing
- [ ] Loading skeletons on all views
- [ ] Toast notifications on all actions
- [ ] End-to-end flow verified with sequential signing
- [ ] Deploy succeeds to Waymaker Host
