# DocuFlow AI — Invoice extraction and purchase order review

[View the portfolio project](https://heydilshan.me/projects/docuflow-intelligent-document-processing)

![Loose paper ribbons pass through a glass prism and emerge as orderly colored strips against deep blue.](https://cdn.sanity.io/images/p8xc6qyp/production/07f2d8e4ee6332be2b1f111eef2ed901cb2bdb8c-1586x992.webp)

> **Planned project · Documentation only**
> This repository contains the design for a future implementation. All examples are hypothetical. There is no runnable software or measured performance yet.

Extract invoice fields, check them against purchase orders and show reviewers the source of each discrepancy.

**Industry** — Procurement, accounts payable and logistics

## The problem

An accounts payable team receives scanned invoices, PDFs and photographs in different layouts. Typing every field twice is slow, yet an apparently small recognition mistake can change a quantity or supplier identity. Reviewers need to inspect the original evidence before accepting a record.

### Who would use it

| User | Decision or task |
| --- | --- |
| Accounts clerk | Check proposed fields beside the original page. |
| Procurement officer | Resolve price and quantity mismatches. |
| Integration engineer | Map approved records into an enterprise resource planning system. |

## A worked example

A supplier bills 12 cartons at LKR 500 each against an order for 10. The invoice total of LKR 6,000 is arithmetically correct. The review screen should still flag two additional cartons, highlight the source row and show the LKR 1,000 difference. A reviewer can request a corrected invoice or document approval of the change.

### First release workflow

1. Upload a generated invoice and select a purchase order from a sample catalog.
2. Extract embedded text where possible. Run optical character recognition on scanned pages and retain page coordinates.
3. Normalize invoice number, supplier, currency, dates, line items, taxes and totals into a versioned schema.
4. Compare line items and totals using explicit rules. Queue uncertain or inconsistent fields for review.
5. Save corrections separately and send only an approved document to a mock ERP connector.

## Proposed design

Use an asynchronous worker for document processing. Separate text recognition from field mapping and arithmetic checks so the same document can be evaluated with several extractors. An export worker consumes approved records and saves a receipt.

### Technology choices

| Initial stack | Responsibility |
| --- | --- |
| Python and FastAPI | Accept files, validate structured output and serve review tasks. |
| PaddleOCR and a PDF parser | Produce words, locations and confidence estimates for each page. |
| PostgreSQL and local object storage | Store document versions, extraction results and review history. |
| Next.js and TypeScript | Display synchronized pages, field highlights and purchase order differences. |

**Later options.** Evaluate a PyTorch layout model or vision-language model against the rules baseline for unfamiliar templates. Keep source evidence mandatory for suggested values.

### Records and interfaces

A document owns pages and extraction runs. Each field stores raw text, normalized value, page, bounding box and extractor version. A review decision references the exact extraction and purchase order revisions.

| Proposed interface | Expected behavior |
| --- | --- |
| `POST /documents` | Create an intake job and return a document ID. |
| `GET /documents/{id}/comparison` | Return proposed fields, source coordinates and differences. |
| `POST /reviews/{id}/approve` | Validate the revision and create a single export request. |

## Correctness and failure handling

- Use decimal arithmetic and explicit rounding rules. A missing total stays unknown.
- Treat document text as untrusted input. Extractors can propose fields but cannot approve or trigger exports.
- If the connector times out, check the receipt by export ID before retrying.

### Running the first pilot

Start locally with synthetic invoices and a disposable ERP simulator. Limit file types, page counts and access to originals. Keep source text out of routine logs. Monitor queue age and extraction failures. A failed run should be repeatable from its original file.

## Implementation plan

1. Create three document layouts and label their fields and expected discrepancies.
2. Build text and OCR paths, then add a deterministic invoice schema and calculation checks.
3. Implement side-by-side review, correction history and receipt-based export.
4. Evaluate on a held-out supplier layout and document the fields that still require manual entry.

**Outside the first release.** Live payments, unattended invoice approval and automatic retraining on reviewer corrections.

## Acceptance tests

| Scenario | Expected outcome |
| --- | --- |
| Invoice total is valid but quantity exceeds the order | The relevant line enters review. |
| A scan obscures the currency | Export is blocked until a reviewer supplies it. |
| Approval is submitted twice | The connector receives one logical export. |

### What to measure

Report field-level exact match, missing-field rate, discrepancy recall and reviewer edits per invoice. Break down results by layout and scan quality. Compare against manually labeled documents.

### Evidence for the first working release

Publish a repeatable setup with sample inputs, the acceptance test results and a short walkthrough of the example above. Include a failure and recovery path. Record the version, environment, workload and limitations alongside any measurements. Update the status at the top when an implementation is available.

## From an invoice review tool to a commercial service

Start with an accounting practice handling supplier bills for more than one client. Each client needs a separate workspace, supplier directory, purchase order records, approval rules and exports. An operator working across two clients should never see a suggested match from the wrong company.

### Document coverage

| Document | Proposed output | Check before approval |
| --- | --- | --- |
| Supplier invoice | Vendor, line items, amounts and due date | Match prices and quantities to a purchase order. |
| Purchase order | Authorized items, quantities and unit prices | Keep revisions separate so the reviewer can see the approved version. |
| Expense receipt | Merchant, date, currency, total and expense category | Flag missing totals and possible duplicate submissions. |
| Bank statement | Dated entries, references and balances | Reconcile opening and closing balances and preserve unmatched transactions. |

Start with invoice and purchase order matching. Add receipts and statements after testing each document type on a separate labeled sample. The first export should be a downloadable Excel workbook with an approved-records sheet and a separate review report. Include document IDs and source-page references so a reviewer can retrace any value.

### Handling corrections and retries

Version each review. If a clerk approves version 3 while another user is editing version 2, reject the stale edit and display the current values. Link export receipts to the approved version. An amended invoice should produce an explicit correction record, preserving the previous approval and export history.

### Pilot and pricing hypothesis

Test a monthly workspace subscription with an included page allowance. Show page usage before batch uploads. Do not charge twice for an internal processing retry. Compare manual entry time, reviewer effort, extraction cost per approved page and unresolved discrepancies using the same synthetic sample. Use these observations to decide whether the subscription saves enough work for a small accounting practice.

**First issue** — Create a paired invoice and purchase order for the carton example above. Test that a correct invoice total still triggers the quantity discrepancy. Export must stay blocked until a reviewer resolves it.

## Start development

```sh
git clone https://github.com/dilshandevxx/docuflow-intelligent-document-processing.git
cd docuflow-intelligent-document-processing
git switch -c feature/invoice-discrepancies
```

Use synthetic fixtures for the first tests. Keep credentials and customer data out of Git. Add setup instructions and test commands when the first working module lands.
