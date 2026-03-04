---
sync:
  type: doc
  layer: Document Signing
build:
  status: todo
  phase: 3
  priority: P0
  depends_on: ["phase-2-fields-and-signing"]
  started_at: null
  completed_at: null
---

# Phase 3: Signed PDF & Audit Trail

**Goal:** Generate a signed PDF by overlaying signatures and field values onto the original PDF using pdf-lib. Store signed copies in Supabase Storage. Full audit trail on document detail. Email notifications at each step. Sequential signing logic (next signer notified after previous completes).

**PRD Reference:** `docs/01-planning/product-requirements/document-signing-prd.md` — Phase 3

---

## What to Build

### 1. Signed PDF Generation

When all signer-role recipients have signed, generate a composite PDF with all field values overlaid onto the original document.

**Library:** `pdf-lib` (npm package — works in the browser, can load existing PDFs and draw onto them)

**File:** `src/services/pdfGenerator.ts`

```typescript
import { PDFDocument, rgb, StandardFonts } from 'pdf-lib'

interface FieldOverlay {
  pageNumber: number;    // 1-indexed
  x: number;             // percentage from left
  y: number;             // percentage from top
  width: number;         // percentage of page width
  height: number;        // percentage of page height
  fieldType: 'signature' | 'initials' | 'date' | 'text' | 'checkbox';
  value: string;         // text value, or base64 PNG data URL for signatures
}

async function generateSignedPDF(
  originalPdfUrl: string,
  fields: FieldOverlay[]
): Promise<Uint8Array>;
```

**Generation logic:**

1. **Load the original PDF:**
   ```typescript
   const existingPdfBytes = await fetch(originalPdfUrl).then(res => res.arrayBuffer())
   const pdfDoc = await PDFDocument.load(existingPdfBytes)
   ```

2. **For each field, overlay the value onto the correct page:**

   **Signature and Initials fields (image overlay):**
   ```typescript
   // value is a base64 data URL: "data:image/png;base64,..."
   const pngImageBytes = base64ToUint8Array(field.value)
   const pngImage = await pdfDoc.embedPng(pngImageBytes)

   const page = pdfDoc.getPage(field.pageNumber - 1)  // 0-indexed
   const pageWidth = page.getWidth()
   const pageHeight = page.getHeight()

   // Convert percentage to actual coordinates
   // Note: PDF coordinates are bottom-left origin, but our percentages are top-left
   const x = (field.x / 100) * pageWidth
   const y = pageHeight - ((field.y / 100) * pageHeight) - ((field.height / 100) * pageHeight)
   const w = (field.width / 100) * pageWidth
   const h = (field.height / 100) * pageHeight

   page.drawImage(pngImage, { x, y, width: w, height: h })
   ```

   **Date and Text fields (text overlay):**
   ```typescript
   const font = await pdfDoc.embedFont(StandardFonts.Helvetica)
   const fontSize = Math.min(12, (field.height / 100) * pageHeight * 0.7)

   const page = pdfDoc.getPage(field.pageNumber - 1)
   const pageWidth = page.getWidth()
   const pageHeight = page.getHeight()

   const x = (field.x / 100) * pageWidth + 4  // 4pt left padding
   const y = pageHeight - ((field.y / 100) * pageHeight) - ((field.height / 100) * pageHeight * 0.7)

   page.drawText(field.value, { x, y, size: fontSize, font, color: rgb(0, 0, 0) })
   ```

   **Checkbox fields (checkmark overlay):**
   ```typescript
   if (field.value === 'true' || field.value === 'checked') {
     const font = await pdfDoc.embedFont(StandardFonts.ZapfDingbats)
     const page = pdfDoc.getPage(field.pageNumber - 1)
     const pageWidth = page.getWidth()
     const pageHeight = page.getHeight()

     const x = (field.x / 100) * pageWidth + 2
     const y = pageHeight - ((field.y / 100) * pageHeight) - ((field.height / 100) * pageHeight * 0.8)
     const size = Math.min(14, (field.height / 100) * pageHeight * 0.8)

     page.drawText('4', { x, y, size, font, color: rgb(0, 0, 0) })  // ZapfDingbats checkmark
   }
   ```

3. **Save and upload the signed PDF:**
   ```typescript
   const signedPdfBytes = await pdfDoc.save()
   const signedBlob = new Blob([signedPdfBytes], { type: 'application/pdf' })

   // Upload to Supabase Storage
   const signedPath = `${organizationId}/${documentId}/signed-${Date.now()}.pdf`
   await supabase.storage
     .from('signing-documents')
     .upload(signedPath, signedBlob, { contentType: 'application/pdf' })

   // Get public URL and update signing_documents.signed_file_url
   const { data: { publicUrl } } = supabase.storage
     .from('signing-documents')
     .getPublicUrl(signedPath)

   await updateDocument(documentId, { signed_file_url: publicUrl })
   ```

4. **Trigger generation automatically when document status becomes `completed`:**
   - After the last signer submits, check all signer-role recipients
   - If all signed: set document status to `completed`, set `completed_at`
   - Generate signed PDF and store URL
   - Log `completed` event

### 2. Download Buttons

Add download actions to the document detail page.

**On document detail (/documents/:id):**
- "Download Original" button — downloads the original unsigned PDF
- "Download Signed PDF" button — downloads the signed copy (only visible when status = completed)
- Both use `<a href={url} download={filename}>` or fetch + blob URL for cross-origin

**On signing confirmation page (after signer submits):**
- If document is now complete: "Download Signed PDF" link
- If not yet complete: "You'll receive a copy when all parties have signed."

**Download event logging:**
- Log a `downloaded` event in signing_events when anyone downloads the signed PDF
- Include IP address and user agent

### 3. Audit Trail

A complete log of every event on a document, displayed as a timeline on the document detail page.

**Audit trail section on document detail:**
- Positioned below the recipient list in the right column
- Timeline display (vertical, most recent at top):
  - Each event: icon + description + timestamp + IP (if available)
  - Events grouped by date

**Event display format:**

| Event Type | Icon | Description |
|-----------|------|-------------|
| created | file-plus | "Document created by [User Name]" |
| sent | send | "Document sent to [Recipient Name] ([email])" |
| viewed | eye | "[Recipient Name] viewed the document" |
| signed | check-circle | "[Recipient Name] signed the document" |
| declined | x-circle | "[Recipient Name] declined — [reason]" |
| expired | clock | "Document expired" |
| completed | check-double | "All signatures collected — signed PDF generated" |
| downloaded | download | "[User/Recipient Name] downloaded the signed PDF" |

**IP and metadata display:**
- Show IP address in muted text next to timestamp
- On hover/click: show user agent
- Format: "March 3, 2026 at 2:15 PM - 192.168.1.1"

**Event creation:**
Ensure events are logged at every stage:
- `created` — when document is first saved (Phase 1)
- `sent` — for each recipient when document is sent (Phase 1)
- `viewed` — when signer opens the signing page (Phase 2, on token validation)
- `signed` — when signer completes and submits (Phase 2, on finish)
- `declined` — when signer declines (Phase 4)
- `completed` — when all signers have signed (auto-triggered)
- `downloaded` — when anyone downloads the signed PDF (this phase)

**IP address capture:**
- For admin (Clerk) events: capture from the browser
- For signer events: capture from the request (pass through API call headers)
- Use a utility function:
  ```typescript
  async function getClientIP(): Promise<string> {
    try {
      const res = await fetch('https://api.ipify.org?format=json')
      const { ip } = await res.json()
      return ip
    } catch {
      return 'unknown'
    }
  }
  ```

### 4. Email Notifications

Send email notifications at key points in the signing workflow. Use a notification service that can be wired to an email delivery system (SMTP, SendGrid, etc.) or simply log the notifications for now.

**File:** `src/services/notifications.ts`

```typescript
interface SigningNotification {
  type: 'document_sent' | 'document_viewed' | 'recipient_signed' | 'document_completed' | 'document_declined' | 'signing_reminder';
  documentId: string;
  recipientId?: string;
  to: string;           // email address
  subject: string;
  body: string;
  signingLink?: string; // for sent/reminder notifications
}

function buildNotification(type: string, document: SigningDocument, recipient?: SigningRecipient): SigningNotification;
async function sendNotification(notification: SigningNotification): Promise<void>;
```

**Notification triggers:**

| Trigger | Who Receives | Subject |
|---------|-------------|---------|
| Document sent | Each recipient | "[Org Name] sent you a document to sign: [Title]" |
| Document viewed | Sender | "[Recipient Name] viewed [Title]" |
| Recipient signed | Sender | "[Recipient Name] signed [Title]" |
| All signed (completed) | Sender + all recipients | "[Title] — All signatures collected" |
| Recipient declined | Sender | "[Recipient Name] declined [Title]" |
| Reminder (Phase 4) | Pending recipients | "Reminder: [Title] is waiting for your signature" |

**Email body for signing request:**
```
Hi [Recipient Name],

[Sender Name] from [Organization Name] has sent you a document to sign:

"[Document Title]"

Click the link below to review and sign:
[Signing Link]

This document expires on [Expiry Date] (if set).

---
Powered by WaymakerOS
```

**Implementation note:**
For Phase 3, implement the notification builder and logger. The actual email delivery can use a Commander edge function or a third-party email service. Log all notifications to console and to a `notification_log` (or just use signing_events with metadata) so the sender can see what was sent.

### 5. Sequential Signing

Implement ordered signing: signers with lower `signing_order` values must complete before higher-order signers are notified.

**Sequential signing logic:**

```typescript
async function processNextSigners(documentId: string) {
  // Get all recipients ordered by signing_order
  const recipients = await getRecipients(documentId, { orderBy: 'signing_order' })

  // Find the current minimum order among unsigned signers
  const unsignedSigners = recipients.filter(r => r.role === 'signer' && r.status !== 'signed')

  if (unsignedSigners.length === 0) {
    // All signed — complete the document
    return
  }

  const nextOrder = Math.min(...unsignedSigners.map(r => r.signing_order))
  const nextSigners = unsignedSigners.filter(r => r.signing_order === nextOrder)

  // Send to next batch (recipients with the same order sign in parallel)
  for (const signer of nextSigners) {
    if (signer.status === 'pending') {
      // Generate token, send email, update status to 'sent'
      await sendToRecipient(documentId, signer)
    }
  }
}
```

**When a signer completes:**
1. Update their status to `signed`
2. Check if all signers at their order level have signed
3. If yes: call `processNextSigners` to notify the next batch
4. If the next batch was already the last: mark document as `completed` and generate signed PDF

**Viewers and approvers:**
- `viewer` role recipients are sent immediately when the document is sent (they just view, no fields)
- `approver` role recipients are treated like signers for ordering purposes but may have different field types

**UI indication:**
On the document detail page, show the signing order visually:
- "Step 1: Jane Smith (Signed March 3)" with green checkmark
- "Step 2: Bob Jones (Waiting)" with grey clock icon
- "Step 3: Carol White (Not yet sent)" with grey dash

### 6. Status Update Logic

Consolidate all document status transition logic into a single utility.

**File:** `src/services/statusEngine.ts`

```typescript
type DocumentStatus = 'draft' | 'sent' | 'partially_signed' | 'completed' | 'declined' | 'expired'

async function recalculateDocumentStatus(documentId: string): Promise<DocumentStatus> {
  const recipients = await getRecipients(documentId)
  const signers = recipients.filter(r => r.role === 'signer')

  // If any signer declined
  if (signers.some(r => r.status === 'declined')) {
    return 'declined'
  }

  // If all signers signed
  if (signers.every(r => r.status === 'signed')) {
    return 'completed'
  }

  // If some signers signed
  if (signers.some(r => r.status === 'signed')) {
    return 'partially_signed'
  }

  // If any signers sent
  if (signers.some(r => r.status === 'sent' || r.status === 'viewed')) {
    return 'sent'
  }

  return 'draft'
}
```

Call `recalculateDocumentStatus` after every recipient status change and update the document accordingly.

---

## Acceptance Criteria

- [ ] Signed PDF generates with all signatures overlaid correctly on the original PDF
- [ ] Signature images (PNG) rendered at correct position and size on PDF pages
- [ ] Text field values rendered as text at correct position
- [ ] Date field values rendered as text
- [ ] Checkbox fields rendered as checkmarks when checked
- [ ] Signed PDF stored in Supabase Storage
- [ ] signing_documents.signed_file_url updated after generation
- [ ] "Download Original" button downloads unsigned PDF
- [ ] "Download Signed PDF" button downloads signed copy (completed documents only)
- [ ] Download event logged in signing_events
- [ ] Audit trail timeline on document detail shows all events
- [ ] Events display correct icons, descriptions, and timestamps
- [ ] IP addresses shown on events
- [ ] Notification builder creates correct email content for all event types
- [ ] Signing request email includes the signing link
- [ ] Completion email sent to all parties
- [ ] Sequential signing: order 2 signers notified only after all order 1 signers complete
- [ ] Signing order displayed visually on document detail
- [ ] Viewers receive document link immediately (not gated by order)
- [ ] Document status recalculated correctly after every recipient status change
- [ ] Document auto-completes when all signers have signed
- [ ] Signed PDF generated automatically on completion
- [ ] Completed event logged
