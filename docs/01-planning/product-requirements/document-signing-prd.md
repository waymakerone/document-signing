# Document Signing — Product Requirements

**Status:** Approved
**Author:** Waymaker
**Date:** 2026-03-03
**Last Updated:** 2026-03-03

## Problem Statement

DocuSign charges $25-65/user/month. HelloSign charges $20-50/user/month. PandaDoc charges $35-65/user/month. For most small and medium businesses, the actual need is simple: upload a contract, assign who needs to sign it, they sign electronically, and you get the signed PDF back. No complex routing trees, no enterprise compliance certifications, no CRM integrations — just signature collection with an audit trail.

The core workflow is universal: a business creates a document (employment contract, vendor agreement, NDA, lease), identifies who needs to sign, sends it out, and waits for signatures. The signer opens a link, reviews the document, draws or types their signature, and submits. The sender gets the completed document with all signatures and a log of who signed when.

This blueprint builds a document signing tool as a WaymakerOS app. Documents are stored in Supabase Storage. Signing data lives in Commander Tables. Recipients can optionally link to Commander Contacts. The app is the view and logic layer — Commander is the data layer. The result is an electronic signature tool that's part of the operating system, not a standalone $25/month subscription.

## Goals

1. **Upload and send documents for signing** — Upload a PDF, assign recipients, send signing links via email
2. **Place signature fields visually** — Drag-and-drop signature, initials, date, text, and checkbox fields onto specific pages of the PDF
3. **Collect signatures without requiring accounts** — Signers open an email link, review, sign, and submit — no account creation needed
4. **Generate signed PDFs** — Overlay all signatures and field values onto the original PDF, producing a completed signed copy
5. **Full audit trail** — Every event (sent, viewed, signed, declined) logged with timestamp and IP address

## Non-Goals

- This is NOT a document editor — users upload finished PDFs, they don't create documents in the app
- This is NOT an enterprise compliance platform — no SOC 2, HIPAA, or eIDAS qualified signatures
- This is NOT a contract management system — no clause library, redlining, or version comparison
- This is NOT a forms builder — signature fields are placed on existing documents, not standalone forms
- This is NOT a notarization tool — no identity verification, witness co-signing, or notary integration

## Data Model

### Core Objects

**Signing Document** — A document uploaded for signature collection.
- Core fields: title, description, file_url (original PDF in Storage), signed_file_url (final signed PDF)
- Status: draft (field placement) -> sent (awaiting signatures) -> partially_signed (some signed) -> completed (all signed) | declined | expired
- Timing: expires_at (nullable), sent_at, completed_at
- Ownership: created_by (Clerk user ID)

**Signing Recipient** — A person who needs to interact with a document.
- Core fields: name, email, role (signer/viewer/approver)
- Ordering: signing_order (integer — sequential signing, lower numbers go first)
- Status: pending -> sent -> viewed -> signed | declined
- Signing: signed_at, declined_reason
- Auth: access_token_hash (for secure email link — bcrypt or SHA-256 hash of the token)
- Integration: commander_contact_id (nullable — link to Commander Contacts)

**Signing Field** — A field placed on a document page, assigned to a specific recipient.
- Placement: page_number (integer), x_position (numeric — percentage from left), y_position (numeric — percentage from top), width (numeric), height (numeric)
- Type: field_type (signature/initials/date/text/checkbox)
- Assignment: recipient_id (who fills this field)
- State: is_required (boolean), value (text — filled when the recipient completes the field)

**Signing Event** — An audit log entry for every significant action.
- Fields: event_type (created/sent/viewed/signed/declined/expired/completed/downloaded), ip_address, user_agent
- Relations: document_id (required), recipient_id (nullable — some events are document-level)

### Tables Schema (Commander Tables)

```
signing_documents
├── id (uuid, PK)
├── organization_id (text, FK -> Clerk org)
├── title (text, required)
├── description (text, nullable)
├── file_url (text, required — original PDF in Supabase Storage)
├── signed_file_url (text, nullable — final signed PDF in Supabase Storage)
├── status (text: draft, sent, partially_signed, completed, declined, expired)
├── expires_at (timestamptz, nullable)
├── created_by (text, Clerk user ID)
├── sent_at (timestamptz, nullable)
├── completed_at (timestamptz, nullable)
├── created_at (timestamptz)
└── updated_at (timestamptz)

signing_recipients
├── id (uuid, PK)
├── document_id (uuid, FK -> signing_documents)
├── organization_id (text, FK -> Clerk org)
├── name (text, required)
├── email (text, required)
├── role (text: signer, viewer, approver)
├── signing_order (integer, default 1 — lower goes first)
├── status (text: pending, sent, viewed, signed, declined)
├── signed_at (timestamptz, nullable)
├── declined_reason (text, nullable)
├── access_token_hash (text, required — hash of the secure access token)
├── commander_contact_id (uuid, nullable — FK -> Commander Contacts)
├── created_at (timestamptz)
└── updated_at (timestamptz)

signing_fields
├── id (uuid, PK)
├── document_id (uuid, FK -> signing_documents)
├── recipient_id (uuid, FK -> signing_recipients)
├── organization_id (text, FK -> Clerk org)
├── field_type (text: signature, initials, date, text, checkbox)
├── page_number (integer, required — 1-indexed)
├── x_position (numeric, required — percentage from left edge, 0-100)
├── y_position (numeric, required — percentage from top edge, 0-100)
├── width (numeric, required — percentage of page width)
├── height (numeric, required — percentage of page height)
├── is_required (boolean, default true)
├── value (text, nullable — filled when recipient completes the field)
├── created_at (timestamptz)
└── updated_at (timestamptz)

signing_events
├── id (uuid, PK)
├── document_id (uuid, FK -> signing_documents)
├── recipient_id (uuid, nullable, FK -> signing_recipients)
├── organization_id (text, FK -> Clerk org)
├── event_type (text: created, sent, viewed, signed, declined, expired, completed, downloaded)
├── ip_address (text, nullable)
├── user_agent (text, nullable)
└── created_at (timestamptz)
```

### Commander Integration Map

| Action | Commander Tool | How |
|--------|---------------|-----|
| All signing data | Tables | `commander-table-operations` -> CRUD on signing_documents, signing_recipients, signing_fields, signing_events |
| Document storage | Storage | Upload original PDFs and signed copies to Supabase Storage `signing-documents` bucket |
| Document templates | Docs | Commander Docs for reusable document template metadata |
| Recipient records | Contacts | Commander Contacts — link recipients to existing contact records via `commander_contact_id` |

## Proposed Solution

### Overview

An internal (EX) app deployed to Waymaker Host that provides complete electronic signature management: document upload, visual field placement, recipient assignment, public signing pages (token-based, no account needed), signature capture, signed PDF generation, and audit trail. All data lives in Commander Tables. Documents in Supabase Storage.

The app has two user types:
1. **Sender (admin)** — Authenticated via Clerk. Uploads documents, places fields, assigns recipients, sends for signing, manages templates.
2. **Signer (external)** — Authenticated via email link token. Views the document, fills assigned fields, draws/types signature, submits.

### Key Views

**Admin Views (Clerk auth required):**

1. **Document List** (`/`) — Home page. Table of all documents, filterable by status. Summary stats at top (pending signatures, completed this month, average completion time).

2. **Upload & Add Recipients** (modal or `/documents/new`) — Upload a PDF, add recipients (name, email, role, signing order). Preview the uploaded PDF.

3. **Field Placement** (`/documents/:id/fields`) — PDF canvas with drag-and-drop field placement. Assign fields to specific recipients (colour-coded by recipient). Field types: signature, initials, date, text, checkbox. Resize and reposition fields.

4. **Document Detail** (`/documents/:id`) — Full document view with status, recipients list with individual statuses, audit trail, download buttons for original and signed PDF.

5. **Templates** (`/templates`) — List of saved templates. Create from template. Template preserves field layout but clears recipient-specific data.

6. **Dashboard** (`/dashboard`) — Documents by status (donut chart), average time to sign, pending signatures count, recent activity feed.

**Signer Views (token auth, no Clerk):**

7. **Signing Page** (`/sign/:documentId/:recipientId?token=xxx`) — PDF viewer with the signer's assigned fields highlighted. Fill each field in order. Signature capture modal (draw on canvas or type name in script font). Confirmation page after submission.

8. **Confirmation Page** — "Your signature has been recorded. You'll receive a copy of the signed document when all parties have signed."

### User Flow

1. Team member uploads a PDF contract
2. Adds recipients: "Jane Smith, jane@client.com, Signer, Order 1" and "Bob Jones, bob@partner.com, Signer, Order 2"
3. Opens field placement — drags a signature field and a date field for Jane on page 3, and the same for Bob on page 4
4. Clicks "Send for Signing"
5. Jane receives an email: "You have a document to sign — [Document Title]"
6. Jane clicks the link, sees the PDF with her fields highlighted in blue
7. Jane clicks the signature field, draws her signature on the canvas, confirms
8. Jane's status changes to "signed", document status changes to "partially_signed"
9. Bob receives his email (sequential signing — he was order 2)
10. Bob opens, signs, confirms
11. Document status becomes "completed", signed PDF is generated
12. Sender and all recipients receive the completed signed PDF

## Scope

### Phase 1 (MVP) — Upload & Recipients

- [ ] App scaffold: React + Vite + Tailwind + dual auth (Clerk for sender, token for signer)
- [ ] Tables schema: signing_documents, signing_recipients, signing_fields, signing_events
- [ ] API layer: CRUD operations for all tables via authenticated edge function
- [ ] Upload PDF document to Supabase Storage
- [ ] Add recipients modal: name, email, role (signer/viewer/approver), signing order
- [ ] Document list with status filters (draft, sent, partially_signed, completed, declined, expired)
- [ ] Document detail page with PDF preview using PDF.js
- [ ] Recipient list on document detail with individual statuses
- [ ] Send button: generates access tokens for each recipient, logs "sent" event

### Phase 2 — Field Placement & Signing

- [ ] PDF canvas overlay for drag-and-drop field placement
- [ ] Field types: signature, initials, date, text, checkbox
- [ ] Assign fields to specific recipients with colour coding
- [ ] Resize and reposition fields on any page
- [ ] Public signing page: recipient opens link, sees PDF with their fields highlighted
- [ ] Fill each field: text input, checkbox toggle, date auto-fill
- [ ] Signature capture modal: canvas for drawing, or type name rendered in script font
- [ ] Confirm and submit: all fields filled -> recipient status = signed
- [ ] Document status updates (partially_signed when some signed, completed when all signed)

### Phase 3 — Signed PDF & Audit Trail

- [ ] Generate signed PDF: overlay field values (signatures, text, dates) onto original PDF using pdf-lib
- [ ] Store signed copy in Supabase Storage, URL saved to signing_documents.signed_file_url
- [ ] Download buttons: original PDF and signed PDF
- [ ] Audit trail table on document detail: timestamp, event type, recipient, IP address
- [ ] Email notifications: document sent (to signers), document viewed, document signed (to sender), all signed / completed
- [ ] Sequential signing: next signer notified only after previous signer completes
- [ ] All-signed -> document status = completed, signed PDF generated automatically

### Phase 4 — Templates & Polish

- [ ] Save document as template: preserves field layout, clears recipient-specific data
- [ ] Create new document from template: pre-placed fields, just add recipients
- [ ] Bulk send: same document to multiple individual signers (each gets their own copy)
- [ ] Expiry settings: days until document expires, auto-expire updates status
- [ ] Auto-reminder emails: remind after X days if not signed
- [ ] Decline flow: signer can decline with reason (required), sender notified
- [ ] Dashboard: documents by status (donut chart), average completion time, pending signatures count, recent activity feed
- [ ] Mobile-responsive signing: responsive PDF viewer, full-screen signature capture on mobile
- [ ] waymaker.config.ts manifest for Host Schema
- [ ] Deploy-ready configuration

### Out of Scope

- Advanced digital signatures (PKI, X.509 certificates, qualified electronic signatures)
- Identity verification (ID upload, knowledge-based authentication)
- Document editing or creation within the app (users upload finished PDFs)
- CRM or contract management integration
- Payment collection alongside signing
- Witness or notary co-signing
- Multi-language document support
- Bulk import of documents from external systems

## Success Criteria

| Metric | Target |
|--------|--------|
| Document upload to send | < 2 minutes to upload PDF, add recipients, place fields, and send |
| Signer completion | < 60 seconds from opening link to submitting signature |
| Signed PDF generation | < 10 seconds after last signature |
| Audit trail accuracy | 100% of events logged with timestamp and IP |
| Build time (with AI) | < 4 hours for all 4 phases |

## Dependencies

- WaymakerOS organization with Commander access
- Commander Tables for data storage
- Supabase Storage for PDF documents
- PDF.js for document rendering (npm package)
- pdf-lib for signed PDF generation (npm package)
- (Optional) Commander Contacts for recipient records

## Risks

| Risk | Likelihood | Impact | Mitigation |
|------|-----------|--------|------------|
| Large PDF files slow rendering | Medium | Medium | Lazy load pages; render only visible pages in PDF.js |
| Signature position inaccuracy | Medium | Medium | Use percentage-based positioning; test across PDF sizes |
| Mobile signature quality | Medium | Low | Full-screen canvas with touch support; offer typed signature as alternative |
| Token security | Low | High | Hash tokens with SHA-256; tokens are single-use per document; expire with document |
| PDF generation quality | Medium | Medium | Use pdf-lib which preserves original PDF structure; test with various PDF types |

## Open Questions

- [x] Internal (EX) or external (CX)? **EX — the sender is internal, signers access via token link**
- [x] Legal validity of signatures? **Simple electronic signatures — legally valid in most jurisdictions for standard business documents under UETA/ESIGN. Not qualified signatures.**
- [x] Signer identity verification? **Out of scope — email link serves as basic identity verification (they have the email address)**
- [ ] Maximum file size for PDFs? **Recommend 25MB — Supabase Storage handles this natively**
