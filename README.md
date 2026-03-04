# Document Signing

A complete electronic signature app built on WaymakerOS. Upload a PDF, place signature fields, assign signers, collect signatures via email link, generate the signed PDF, and keep a full audit trail — all integrated with Commander Tables, Storage, and Contacts.

## What You Get

- **Document Upload** — Upload a PDF contract, agreement, or form to Supabase Storage
- **Field Placement** — Drag-and-drop signature, initials, date, text, and checkbox fields onto specific pages of the PDF
- **Recipient Management** — Assign signers by name and email, set signing order for sequential workflows, colour-code fields per signer
- **Email Signing Links** — Recipients receive an email with a secure link — no account or login required
- **Signature Capture** — Signers draw their signature on a canvas pad or type their name rendered in a script font
- **Signed PDF Generation** — All signatures and field values are overlaid onto the original PDF, producing a completed signed copy
- **Audit Trail** — Every action is logged: sent, viewed, signed, declined — with timestamp and IP address
- **Templates** — Save a document layout as a reusable template with pre-placed fields
- **Dashboard** — Documents by status, average time to sign, pending signatures count, recent activity

## Replaces

| Tool | Typical Cost | What You Save |
|------|-------------|---------------|
| DocuSign | $25-65/user/month | $300-780/user/year |
| HelloSign (Dropbox Sign) | $20-50/user/month | $240-600/user/year |
| PandaDoc | $35-65/user/month | $420-780/user/year |

Most SMBs need simple signing: upload a contract, assign who needs to sign, they sign electronically, you get the signed PDF. No complex routing, no enterprise compliance — just signature collection.

## Commander Tools Used

| Tool | How Document Signing Uses It |
|------|------|
| **Tables** | All signing data (documents, recipients, fields, events) |
| **Storage** | Original PDFs and signed copies |
| **Docs** | Document templates for reusable layouts |
| **Contacts** | Link recipients to existing contact records |

## How to Build

1. Clone this blueprint into your project
2. Open `CLAUDE.md` — it's the router file for your AI coding tool
3. Read the PRD in `docs/01-planning/product-requirements/`
4. Work through the 4 phase prompts in `docs/02-working/prompts/active/`
5. Point Claude Code, Cursor, or Codex at each phase and build

**Estimated build time:** 3-4 hours across all 4 phases.

## Build Phases

| Phase | What You Get |
|-------|-------------|
| 1 — Upload & Recipients | App scaffold with dual auth, schema, PDF upload, add recipients, document list with status filters, document detail with PDF preview |
| 2 — Fields & Signing | Drag-and-drop field placement on PDF, public signing page, signature capture (draw or type), field completion flow |
| 3 — Signed PDF & Audit | Generate signed PDF with overlaid signatures, download, audit trail, email notifications, sequential signing |
| 4 — Templates & Polish | Reusable templates, bulk send, expiry and reminders, decline flow, dashboard, mobile-responsive signing |

## Prerequisites

- WaymakerOS organization with Commander access
- Commander Tables enabled
- Supabase Storage bucket for signing documents
- (Optional) Commander Contacts for recipient records
