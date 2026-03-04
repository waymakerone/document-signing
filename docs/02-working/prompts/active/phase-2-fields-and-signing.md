---
sync:
  type: doc
  layer: Document Signing
build:
  status: todo
  phase: 2
  priority: P0
  depends_on: ["phase-1-upload-and-recipients"]
  started_at: null
  completed_at: null
---

# Phase 2: Field Placement & Signing

**Goal:** PDF canvas overlay for drag-and-drop field placement (signature, initials, date, text, checkbox), colour-coded by recipient. Public signing page where recipients open a link, see the PDF with their fields highlighted, fill each field, draw or type their signature, and submit.

**PRD Reference:** `docs/01-planning/product-requirements/document-signing-prd.md` — Phase 2

---

## What to Build

### 1. Field Placement Page (/documents/:id/fields)

A full-screen PDF editor where the sender places signing fields onto document pages and assigns them to recipients.

**Layout:**
- Left sidebar (240px): field type palette + recipient selector
- Main area: PDF rendered at scale with draggable field overlays
- Top bar: page navigation, zoom controls, save button, "Send for Signing" button

**Left Sidebar — Field Types:**
- Draggable field chips, one per type:
  - **Signature** (icon: pen-tool) — full signature capture
  - **Initials** (icon: type) — smaller initial capture
  - **Date** (icon: calendar) — auto-fills with signing date
  - **Text** (icon: text-cursor) — free text input
  - **Checkbox** (icon: check-square) — boolean toggle
- Each chip is draggable onto the PDF canvas

**Left Sidebar — Recipient Selector:**
- List of recipients with their colour dots (from Phase 1 palette)
- Radio-select active recipient: all new fields placed are assigned to the selected recipient
- Fields on the PDF are outlined in the recipient's colour
- Clicking a recipient highlights only their fields on the PDF

**PDF Canvas:**
- Render the PDF using PDF.js on a `<canvas>` element
- Overlay a transparent `<div>` layer on top for field placement
- Fields are absolutely positioned `<div>` elements over the PDF
- Page navigation: render one page at a time with prev/next buttons and page dropdown

**Drag-and-drop field placement:**
1. Select a recipient from the sidebar
2. Drag a field type from the palette onto the PDF
3. Field appears as a coloured rectangle with the field type icon + recipient name
4. Field is positioned using percentage-based coordinates (x_position, y_position as percentages of page dimensions)
5. Resize handles on each field (bottom-right corner drag)
6. Click a placed field to select it — show border handles and a small toolbar:
   - Recipient assignment dropdown (reassign to different recipient)
   - Required/optional toggle
   - Delete button
7. Drag placed fields to reposition

**Field sizing defaults (percentage of page):**
| Field Type | Width | Height |
|-----------|-------|--------|
| Signature | 20% | 5% |
| Initials | 8% | 4% |
| Date | 15% | 3% |
| Text | 25% | 3% |
| Checkbox | 2.5% | 2.5% |

**Save behaviour:**
- Auto-save every 5 seconds if changes detected (debounced)
- Manual "Save" button in top bar
- Save creates/updates/deletes signing_fields records via `commander-table-operations`
- Track local state and sync to database: create new fields (insert), update position/size (update), remove deleted fields (delete)

**"Send for Signing" button (top bar):**
- Validates: every signer-role recipient has at least one required field assigned
- If validation fails: show which recipients are missing fields (highlight in red in sidebar)
- If valid: run the send logic from Phase 1 (generate tokens, update statuses, log events)
- Navigate to document detail page after sending

### 2. PDF Rendering Utilities

Create a shared PDF rendering module used by both the field placement page and the signing page.

**File:** `src/lib/pdf.ts`

```typescript
import * as pdfjsLib from 'pdfjs-dist'

interface PDFPage {
  pageNumber: number;
  width: number;
  height: number;
}

interface PDFDocument {
  numPages: number;
  pages: PDFPage[];
}

// Load a PDF from URL and return metadata
async function loadPDF(url: string): Promise<PDFDocument>;

// Render a specific page to a canvas element
async function renderPage(
  pdf: pdfjsLib.PDFDocumentProxy,
  pageNumber: number,
  canvas: HTMLCanvasElement,
  scale: number
): Promise<void>;

// Convert pixel coordinates to percentage-based coordinates
function pixelToPercent(x: number, y: number, pageWidth: number, pageHeight: number): { x: number, y: number };

// Convert percentage coordinates back to pixels for rendering
function percentToPixel(x: number, y: number, pageWidth: number, pageHeight: number): { x: number, y: number };
```

### 3. Public Signing Page (/sign/:documentId/:recipientId)

The page that signers see when they click the email link. No Clerk auth — token-based access only.

**Token validation flow:**
1. Read `token` from URL query params
2. Send token + recipientId to a validation endpoint
3. Server hashes the token (SHA-256) and compares to `signing_recipients.access_token_hash`
4. If valid: return recipient data + document data + fields assigned to this recipient
5. If invalid: show "Invalid or expired link" error page
6. Store token in sessionStorage for subsequent requests
7. Log "viewed" event in signing_events

**Error states:**
- Invalid access link: "This signing link is invalid. Please contact the sender for a new link."
- Expired document: "This document has expired and is no longer available for signing."
- Already signed: "You have already signed this document. [Download signed copy]" (if completed)
- Declined: "You declined this document on [date]."

**Signing page layout:**
- Clean, distraction-free design — no sidebar, no navigation, just the document
- Top bar: document title, sender's organization name, progress indicator ("2 of 4 fields completed")
- Main area: PDF rendered with this recipient's fields highlighted
- Bottom bar: "I agree to use electronic signatures" legal text + "Finish" button (disabled until all required fields are filled)

**PDF with field overlays:**
- Render PDF using PDF.js (same as field placement, but read-only document)
- This recipient's fields shown as highlighted, clickable areas on the PDF
- Colour: light blue background with blue border for unfilled fields
- Completed fields: light green background with green border
- Fields from other recipients: not shown (they don't need to see them)
- Page navigation to move between pages with fields

**Field interaction (click a field):**
Each field type has its own interaction:

**Signature field:**
- Click opens the Signature Capture Modal (see below)
- After capture: show the signature image in the field area
- Click again to recapture

**Initials field:**
- Same as signature but smaller capture area
- Pre-populate with first letters of the signer's name

**Date field:**
- Auto-fills with today's date when clicked
- Formatted as the document's locale date (e.g., "March 3, 2026")
- User can click to change the date via a date picker

**Text field:**
- Click to open inline text input
- Type text, press Enter or click away to save
- Value stored in `signing_fields.value`

**Checkbox field:**
- Click to toggle checked/unchecked
- Visual: empty square -> checked square with checkmark

### 4. Signature Capture Modal

A full-screen (on mobile) or centered modal (on desktop) for drawing or typing a signature.

**Two tabs:**

**Tab 1: Draw**
- HTML5 Canvas element for freehand drawing
- Canvas size: 400x150px on desktop, full-width on mobile
- Black ink on white background
- Pen tool with smooth bezier curves (use `quadraticCurveTo` for smooth lines)
- Touch support: works with finger on mobile, stylus on tablet
- "Clear" button to reset the canvas
- Line width: 2px
- Show a baseline guide (light grey dashed line at 75% height)

**Canvas drawing implementation:**
```typescript
const canvas = canvasRef.current
const ctx = canvas.getContext('2d')

let isDrawing = false
let lastX = 0
let lastY = 0

function handleMouseDown(e: MouseEvent) {
  isDrawing = true
  lastX = e.offsetX
  lastY = e.offsetY
}

function handleMouseMove(e: MouseEvent) {
  if (!isDrawing) return
  ctx.beginPath()
  ctx.moveTo(lastX, lastY)
  ctx.quadraticCurveTo(lastX, lastY, (lastX + e.offsetX) / 2, (lastY + e.offsetY) / 2)
  ctx.stroke()
  lastX = e.offsetX
  lastY = e.offsetY
}

// Touch equivalents for mobile
function handleTouchStart(e: TouchEvent) { ... }
function handleTouchMove(e: TouchEvent) { ... }
```

**Tab 2: Type**
- Text input field where signer types their name
- Below the input: live preview showing the typed name rendered in a script/cursive font
- Font options (select one of 3-4 script fonts):
  - `Dancing Script` (Google Font)
  - `Great Vibes` (Google Font)
  - `Sacramento` (Google Font)
  - `Pacifico` (Google Font)
- Preview rendered on a canvas for consistent output (not just CSS font — canvas ensures the signature can be exported as an image)

**Type-to-signature rendering:**
```typescript
function renderTypedSignature(name: string, font: string, canvas: HTMLCanvasElement) {
  const ctx = canvas.getContext('2d')
  ctx.clearRect(0, 0, canvas.width, canvas.height)
  ctx.font = `48px "${font}"`
  ctx.fillStyle = '#000000'
  ctx.textBaseline = 'middle'
  ctx.fillText(name, 20, canvas.height / 2)
}
```

**Modal actions:**
- "Apply" — saves the signature canvas as a data URL (PNG), stores in the field's value
- "Clear" — clears the canvas
- "Cancel" — closes modal without saving

**Signature data storage:**
- Drawn signature: export canvas as `canvas.toDataURL('image/png')` — stored as base64 data URL in `signing_fields.value`
- Typed signature: render on canvas, then export the same way
- Both methods produce a consistent PNG data URL for later overlay onto the signed PDF

### 5. Field Completion Flow

As the signer fills fields, track progress and update the UI.

**Progress tracking:**
- Count required fields for this recipient
- Count completed fields (value is not null/empty)
- Progress bar or text: "3 of 5 fields completed"
- When all required fields are filled: enable the "Finish" button

**Finish button flow:**
1. User clicks "Finish"
2. Confirm dialog: "By clicking 'Sign', you agree that your electronic signature is the legal equivalent of your manual signature."
3. On confirm:
   a. Save all field values to Commander Tables
   b. Update recipient status to `signed`, set `signed_at`
   c. Log `signed` event in signing_events (with IP address and user agent)
   d. Check if all signer-role recipients have signed:
      - If yes: update document status to `completed`, set `completed_at`
      - If no: update document status to `partially_signed`
      - If sequential signing: check if the next-order recipients need to be notified (Phase 3)
   e. Show confirmation page: "Your signature has been recorded."

**Confirmation page:**
- Green checkmark icon
- "Thank you, [Name]"
- "Your signature has been recorded on [Document Title]."
- "You'll receive a copy of the signed document when all parties have signed."
- "You can close this page."

### 6. Field State Management

Use React state to manage field values locally during the signing session, then batch-save on "Finish".

**File:** `src/hooks/useSigningSession.ts`

```typescript
interface SigningSession {
  document: SigningDocument;
  recipient: SigningRecipient;
  fields: SigningField[];
  fieldValues: Record<string, string>;  // fieldId -> value
  completedCount: number;
  requiredCount: number;
  isComplete: boolean;
  setFieldValue: (fieldId: string, value: string) => void;
  submitSignature: () => Promise<void>;
}

function useSigningSession(documentId: string, recipientId: string, token: string): SigningSession;
```

---

## Acceptance Criteria

- [ ] Field placement page renders PDF with page navigation
- [ ] Drag field type from palette onto PDF creates a positioned field
- [ ] Fields display with recipient's colour and field type icon
- [ ] Click field to select — shows resize handles and toolbar
- [ ] Reassign field to different recipient via dropdown
- [ ] Toggle required/optional on a field
- [ ] Delete a placed field
- [ ] Drag to reposition placed fields
- [ ] Resize fields via corner handle
- [ ] Fields saved to signing_fields table with percentage-based coordinates
- [ ] Auto-save every 5 seconds
- [ ] "Send for Signing" validates all signers have fields
- [ ] Signing page loads without Clerk auth (token-based)
- [ ] Invalid token shows error message
- [ ] Expired document shows error message
- [ ] Already-signed shows confirmation with download link
- [ ] PDF renders with recipient's fields highlighted
- [ ] Signature field click opens capture modal
- [ ] Draw tab: freehand drawing on canvas with smooth curves
- [ ] Draw tab: touch support for mobile
- [ ] Draw tab: clear button resets canvas
- [ ] Type tab: text input with live preview in script font
- [ ] Type tab: 3-4 font options
- [ ] Type tab: preview rendered on canvas
- [ ] "Apply" saves signature as PNG data URL in field value
- [ ] Initials field works (smaller capture)
- [ ] Date field auto-fills with today's date
- [ ] Text field accepts typed text
- [ ] Checkbox field toggles on click
- [ ] Progress indicator shows completed vs required fields
- [ ] "Finish" button disabled until all required fields filled
- [ ] Confirm dialog with legal text on finish
- [ ] Recipient status updated to "signed" on finish
- [ ] Document status updated (partially_signed or completed)
- [ ] Signing event logged with IP and user agent
- [ ] Confirmation page shown after successful signing
