# Document Signing

Upload documents, assign signers, collect electronic signatures, and track signing status — powered by Commander Tables, Docs, and Storage.

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Frontend | React + TypeScript + Vite + Tailwind CSS |
| Auth (Sender) | Clerk (via WaymakerOS) |
| Auth (Signer) | Token-based access via email link (no account needed) |
| Data | Commander Tables (Supabase PostgreSQL) |
| Storage | Supabase Storage (signing-documents bucket) |
| PDF Rendering | PDF.js (document viewing) |
| PDF Generation | pdf-lib (overlay signatures onto original PDF) |
| Signature Capture | Canvas API (draw) + Script font (type) |
| Contacts | Commander Contacts (recipient records) |
| Hosting | Waymaker Host (EX app) |

## Documentation

| Folder | Contents |
|--------|----------|
| `docs/01-planning/product-requirements/` | PRD — data model, views, dual auth, integration map |
| `docs/02-working/prompts/active/` | Build prompts — 4 phases with YAML front matter |
| `docs/02-working/sessions/` | Session briefs as you build |
| `docs/03-knowledge/` | Patterns discovered during the build |

## Build Phases

| Phase | Prompt | Status |
|-------|--------|--------|
| 1 — Upload & Recipients | `docs/02-working/prompts/active/phase-1-upload-and-recipients.md` | todo |
| 2 — Fields & Signing | `docs/02-working/prompts/active/phase-2-fields-and-signing.md` | todo |
| 3 — Signed PDF & Audit | `docs/02-working/prompts/active/phase-3-signed-pdf-and-audit.md` | todo |
| 4 — Templates & Polish | `docs/02-working/prompts/active/phase-4-templates-and-polish.md` | todo |

## Data Model (Quick Reference)

```
signing_documents ──< signing_recipients ──< signing_fields
       │                     │
       └── signing_events ───┘
       │
  original PDF + signed PDF
  (Supabase Storage)
```

- **Document** is the core record — one row per document to be signed. Links to original PDF in Storage and (after completion) the signed PDF.
- **Recipient** is a person who needs to sign, view, or approve the document. Has a signing order for sequential signing and an access token hash for secure email links.
- **Field** is a signature, initials, date, text, or checkbox field placed on a specific page of the document, assigned to a specific recipient.
- **Event** is an audit log entry — every action (created, sent, viewed, signed, declined, expired, completed, downloaded) is recorded with timestamp and IP address.

## Dual Auth Model (CRITICAL)

This app has TWO types of users:

| User Type | Auth Method | Routes | Can Do |
|-----------|------------|--------|--------|
| **Sender (Internal Team)** | Clerk auth (`useAuth()`) | `/`, `/documents/*`, `/templates/*`, `/dashboard` | Upload documents, place fields, assign recipients, send for signing, view audit trail, manage templates |
| **Signer (External)** | Token-based via email link | `/sign/:documentId/:recipientId?token=xxx` | View document, fill assigned fields, draw/type signature, decline with reason |

**Sender routes** use standard Clerk auth — `getToken()` -> Bearer token on API calls.

**Signer routes** use a token-based system:
- Signer receives an email with a link: `https://app.example.com/sign/:documentId/:recipientId?token=abc123`
- Token is validated against `signing_recipients.access_token_hash`
- Token stored in sessionStorage for subsequent requests
- No Clerk dependency for signers — they never sign in to WaymakerOS

## Commander Integration

| Action | Commander Tool | API |
|--------|---------------|-----|
| All signing data | Tables | `commander-table-operations` -> CRUD on signing_documents, signing_recipients, signing_fields, signing_events |
| Document storage | Storage | Supabase Storage bucket `signing-documents` — original PDFs and signed copies |
| Document templates | Docs | Commander Docs for reusable document templates |
| Recipient records | Contacts | Commander Contacts — link recipients to existing contact records |

## Critical Rules

- All data lives in Commander Tables — the app is the view + logic layer
- Sender auth via Clerk: `useAuth().getToken()` -> Bearer token on all admin API calls
- Signer auth via email link token: validated server-side against `signing_recipients.access_token_hash`
- API calls POST to `${SUPABASE_URL}/functions/v1/{function-name}` with `{ action, data }` body
- Document uploads go to Supabase Storage, URL saved on the document record
- Signers ONLY see the document they were sent — they cannot browse other documents
- Signer-facing routes must work WITHOUT Clerk loaded
- Signing page must work on mobile — responsive PDF viewer and full-screen signature capture
- Design tokens: Indigo `#4F46E5` primary, Green `#059669` for completed/signed, Yellow `#D97706` for pending/waiting, Red `#DC2626` for declined/expired
- Use Geist font family
- All tables scoped by `organization_id` with RLS policies

## How to Build

1. Read the PRD: `docs/01-planning/product-requirements/document-signing-prd.md`
2. Work through each phase prompt in order
3. Update the YAML `status` field as you go: `todo` -> `in-progress` -> `review` -> `done`
4. Write session briefs in `docs/02-working/sessions/completed/` between sessions

## Quick Reference

| What | How |
|------|-----|
| Dev server | `npm run dev` |
| Build | `npm run build` |
| Tables API | `commander-table-operations` -> `query`, `insert`, `update`, `delete` |
| Storage API | Supabase Storage -> `signing-documents` bucket |
| Sender auth | Clerk `useAuth().getToken()` |
| Signer auth | Email link token in query param -> validate against `access_token_hash` |
| PDF rendering | PDF.js for viewing, pdf-lib for generating signed copies |
| Signature capture | Canvas API for drawing, script font rendering for typed signatures |
