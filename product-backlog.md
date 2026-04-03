# Customer Material Custody Platform — Product Backlog

**Version:** 1.0
**Date:** April 3, 2026
**Design Reference:** High-Level Design v2 (Single-Tenant, SCT)
**Requirements Reference:** requirements.md

---

## Estimation Guide

T-shirt sizes reflecting relative effort, complexity, and uncertainty:

| Size | Meaning | Typical Duration | Example |
|------|---------|-----------------|---------|
| **S** | Small, well-understood | 1–2 days | Config change, single API endpoint, simple UI component |
| **M** | Moderate complexity | 2–4 days | Feature with basic logic, one integration touch point |
| **L** | Significant effort | 3–5 days | Feature with business logic, validation, and UI |
| **XL** | Large, multi-component | 1–2 weeks | Integration + edge cases spanning multiple services |

---

## Epic Summary

| Epic | Phase | Sizes | Stories |
|------|-------|-------|---------|
| E1: Infrastructure & Foundation | P1 | 5L, 2M, 1S | 8 |
| E2: Document Processing & AI | P1 | 1XL, 2L, 3M, 1S | 7 |
| E3: Contract Management | P1 | 2L, 2M, 1S | 5 |
| E4: Receipt & Inbound Reconciliation | P1 | 2L, 4M | 6 |
| E5: Tank Inventory & Storage | P1 | 1XL, 1L, 2M, 1S | 5 |
| E6: Shipment Tracking | P1 | 1L, 2M, 1S | 4 |
| E7: Invoice Reconciliation | P1 | 4L, 2M | 6 |
| E8: Customer Portal | P1 | 1XL, 2L, 3M, 1S | 7 |
| E9: Notifications & Alerts | P1 | 1L, 2M, 1S | 4 |
| E10: Batch Processing & Yield | P2 | 1XL, 3L, 2M | 6 |
| E11: Index Pricing & Advanced Contracts | P2 | 3L, 2M | 5 |
| E12: Portal Expansion | P2 | 2L, 2M | 4 |
| E13: Inbound Supplier Validation | P3 | 4L, 1M | 5 |
| E14: Analytics & Anomaly Detection | P3 | 1XL, 2L, 2M | 5 |
| E15: Dispute Resolution & Escalation | P3 | 2L, 2M | 4 |
| **Total** | | | **81** |

---

## Phase 1 — Pilot (Weeks 1–12)

### E1: Infrastructure & Foundation

Sets up the development environment, database, deployment pipeline, and core application framework. Everything else depends on this.

| ID | Story | Size | Req IDs | Acceptance Criteria |
|----|-------|------|---------|-------------------|
| E1-01 | As a developer, I need a PostgreSQL database deployed with the core schema (Customer, Contract, Material, Tank, CustodyEvent, ReconciliationResult, User tables) so that all services have a data store. | L | NFR-AV02, NFR-AV04 | Multi-AZ RDS instance running. Schema migrated. Connection from API service verified. Automated backups confirmed. |
| E1-02 | As a developer, I need an S3 bucket configured with versioning and server-side encryption for document storage. | S | NFR-SE02, NFR-AV05 | Bucket created. Versioning enabled. AES-256 encryption active. Upload/download from API service verified. |
| E1-03 | As a developer, I need an SQS queue configured for async event processing with a dead-letter queue for failures. | M | NFR-AV03 | Main queue and DLQ created. Messages published and consumed successfully. Failed messages route to DLQ after 3 retries. |
| E1-04 | As a developer, I need a FastAPI application deployed on ECS Fargate with health check endpoints, structured logging, and CORS configuration. | L | NFR-PE01 | API service running on Fargate. Health check returns 200. Logs visible in CloudWatch. CORS allows portal origin. |
| E1-05 | As a developer, I need a React application scaffolded and deployed via CloudFront with the tab-based navigation structure, authentication integration, and role-aware routing. | L | FR-P01, NFR-SE03 | Portal loads in browser. Login flow works. Routes restricted by role. Deployed via CI/CD. |
| E1-06 | As a developer, I need a CI/CD pipeline (GitHub Actions) that builds, tests, and deploys the API and portal to staging and production environments. | L | — | Push to main triggers build. Tests run. Staging deploys automatically. Production deploys on manual approval. |
| E1-07 | As a developer, I need user authentication with SSO support for SCT staff and email/password for customer users, with role-based access control enforced at the API layer. | L | NFR-SE03, NFR-SE04, FR-P02 | SSO login works for SCT users. Email/password works for customer users. API rejects unauthorized requests. Customer users cannot access other customers' data. |
| E1-08 | As a developer, I need an immutable audit log that records all data modifications, user actions, and reconciliation decisions. | M | NFR-SE05, NFR-DI01 | Audit entries written on every create/update/delete. Entries include user, timestamp, action, before/after. Log is append-only (no update/delete on audit table). |

### E2: Document Processing & AI

Enables upload, classification, and AI extraction of chemical custody documents. Core capability that feeds receipt, shipment, and invoice workflows.

| ID | Story | Size | Req IDs | Acceptance Criteria |
|----|-------|------|---------|-------------------|
| E2-01 | As an SCT operator, I can upload documents (PDF or image) through the portal and have them stored in S3 with metadata (upload time, uploader, source channel). | M | FR-D01 | Upload button on portal. File stored in S3. Metadata recorded in database. File retrievable for viewing. |
| E2-02 | As a system, I can receive documents via email attachment and route them to S3 for processing. | L | FR-D01 | Email received at configured address. Attachment extracted and stored in S3. Metadata includes sender, subject, timestamp. |
| E2-03 | As a system, I can receive documents via S3 file drop (from external systems) and trigger processing automatically. | M | FR-D01 | File dropped in designated S3 prefix triggers processing. File moved to processed prefix after ingestion. |
| E2-04 | As a system, I can automatically classify incoming documents by type (weight cert, BOL, CoA, invoice, contract) using Claude API. | L | FR-D02 | Document classified on arrival. Classification type stored. Misclassified documents routable to manual review. Accuracy target: >90%. |
| E2-05 | As a system, I can extract structured fields from weight certificates, BOLs, and invoices using Claude API, attaching confidence scores to each field. | XL | FR-D03, FR-R03 | Extraction returns structured JSON with field-level confidence. Fields populate the appropriate custody event record. Low-confidence fields flagged for review. |
| E2-06 | As an SCT operator, I can review extracted document data alongside the original document and correct any errors before the data is finalized. | M | FR-D04 | Side-by-side view: original document on left, extracted fields on right. Fields editable. Save commits corrections. |
| E2-07 | As a system, I enforce completeness requirements — custody events remain in PENDING status until all required documents are attached. | S | FR-D05, FR-N02 | Receipt without weight cert stays PENDING. Shipment without BOL stays PENDING. PENDING events visible in portal with "missing documents" indicator. |

### E3: Contract Management

Allows SCT to set up customer contracts with pricing terms and tolerances that drive all downstream reconciliation.

| ID | Story | Size | Req IDs | Acceptance Criteria |
|----|-------|------|---------|-------------------|
| E3-01 | As an SCT operator, I can create a new customer record with company name, ERP reference, and contact information. | S | — | Customer created via portal form. Appears in customer list. Editable. |
| E3-02 | As an SCT operator, I can create a contract for a customer with effective/expiry dates, pricing terms (fixed-rate or per-unit), and associate it with specific materials. | L | FR-C01, FR-C02 | Contract form with required fields. Pricing model stored as structured data. Only one active contract per customer-material combination. |
| E3-03 | As an SCT operator, I can set tolerance thresholds on a contract for receipt variance, volume matching, and yield, with system-provided defaults that I can override. | M | FR-C03 | Tolerance fields on contract form. Defaults pre-populated. Overridable. Tolerances used by the reconciliation engine. |
| E3-04 | As an SCT operator, I can define the bill of materials (BoM) on a contract specifying expected input-to-output yield ratios per product. | M | FR-C04 | BoM section on contract form. Input material, output material, expected yield ratio. Stored as structured data. |
| E3-05 | As an SCT operator, I can upload a contract PDF and have it linked to the contract record for reference. | L | FR-C06 (partial) | Upload stores PDF in S3. Link displayed on contract detail page. (AI extraction of contract terms deferred to P2.) |

### E4: Receipt & Inbound Reconciliation

Records inbound material deliveries and runs the first reconciliation check — weight cert vs. tank gauge.

| ID | Story | Size | Req IDs | Acceptance Criteria |
|----|-------|------|---------|-------------------|
| E4-01 | As an SCT operator, I can record an inbound receipt with material type, customer, carrier, vehicle ID, and quantity from the weight certificate. | M | FR-R01 | Receipt form in portal. CustodyEvent (type=receipt) created. Associated with correct customer and material. |
| E4-02 | As a system, when a weight certificate is uploaded and extracted, I automatically create or update the receipt record with the extracted data. | L | FR-R02, FR-R03 | Document upload triggers extraction. Extracted fields auto-populate receipt. Receipt linked to document. |
| E4-03 | As a system, I capture the tank gauge reading at receipt time and store it alongside the weight certificate quantity. | M | FR-R04 | Tank gauge reading recorded with timestamp and gauge ID. Both weight cert qty and gauge qty visible on the receipt record. |
| E4-04 | As a system, I automatically compare weight cert quantity against tank gauge quantity and write a ReconciliationResult with PASS, FLAG, or FAIL based on the contract tolerance. | L | FR-R05 | Reconciliation runs automatically on receipt creation. Result includes expected, actual, variance, tolerance, and status. PASS if within tolerance; FLAG if above; FAIL if above critical threshold. |
| E4-05 | As an SCT operator, I can view receipt details including both quantities, the variance, the reconciliation result, and the linked weight certificate document. | M | FR-P04 | Receipt detail page shows all fields. Document viewable inline. Reconciliation status displayed with color coding (green/amber/red). |
| E4-06 | As an SCT operator, I can resolve a flagged receipt reconciliation by adding a resolution note explaining the variance. | M | NFR-DI01, FR-I06 | Resolve button on flagged receipts. Resolution note required. Original result preserved. Resolution recorded in audit log. |

### E5: Tank Inventory & Storage

Provides live tank visibility and continuous custody balance tracking — the "no phone call needed" capability from the pitch.

| ID | Story | Size | Req IDs | Acceptance Criteria |
|----|-------|------|---------|-------------------|
| E5-01 | As a developer, I need a tank gauge polling service that reads levels from configured instruments on a schedule (default: every 5 minutes) via Modbus/TCP or REST API. | XL | FR-S01, FR-S03, IR-01 | Polling service runs on schedule. Readings stored with tank ID, timestamp, level, and volume. Missed readings logged. At least one protocol working for pilot. |
| E5-02 | As an SCT operator, I can configure tanks in the system with tag, material assignment, capacity, gauge type, and gauge endpoint. | M | — | Tank configuration form in portal. Tank list view. Editable. Gauge endpoint tested on save. |
| E5-03 | As a system, I maintain a running custody balance per customer per material, updated on receipt, batch, and shipment events. | L | FR-S02, NFR-DI02 | Balance recalculated from event history. Matches running total. Balance viewable on dashboard. |
| E5-04 | As a customer portal user, I can see my live tank balances by material on the dashboard without making a request. | M | FR-P03 | Dashboard loads balances automatically. Refresh interval configurable. Customer sees only their own materials. |
| E5-05 | As a system, I flag unexpected inventory drops that don't correspond to a recorded batch or shipment event. | S | FR-S04 | Alert generated when tank level drops by more than a configurable threshold with no matching event. Alert visible in portal and sent via email. |

### E6: Shipment Tracking

Records outbound material dispatches, adjusts custody balances, and validates against customer orders.

| ID | Story | Size | Req IDs | Acceptance Criteria |
|----|-------|------|---------|-------------------|
| E6-01 | As an SCT operator, I can record an outbound shipment with material, customer, shipped quantity, carrier, BOL number, and destination. | M | FR-SH01 | Shipment form in portal. CustodyEvent (type=shipment) created. Custody balance decreased by shipped quantity. |
| E6-02 | As a system, when a BOL is uploaded and extracted, I auto-populate the shipment record with extracted data. | L | FR-SH02 | BOL upload triggers extraction. Fields map to shipment record. Low-confidence extractions flagged. |
| E6-03 | As a system, I compare shipped quantity against the customer's order quantity and flag discrepancies beyond tolerance. | M | FR-SH03 | Reconciliation result written. Variance calculated. FLAG if over tolerance. |
| E6-04 | As a customer portal user, I can view my shipment history with BOL details and reconciliation status. | S | FR-P04 | Shipment list filterable by date, material. Detail view shows all data and linked BOL document. |

### E7: Invoice Reconciliation

The highest-value P1 capability — auto-validating toll invoices before they reach AP.

| ID | Story | Size | Req IDs | Acceptance Criteria |
|----|-------|------|---------|-------------------|
| E7-01 | As an SCT finance user, I can enter a toll processing invoice with vendor reference, line items (material, quantity, rate, amount), total, and billing period. | M | FR-I01 | Invoice form in portal. CustodyEvent (type=invoice) created. Line items stored as structured data. |
| E7-02 | As a system, I validate the invoiced rate against the contract rate and flag any deviation. | L | FR-I01 | Rate comparison runs automatically. Exact match required. Any delta generates a FAIL result with the specific amount and percentage. |
| E7-03 | As a system, I validate the invoiced volume against the sum of batch/shipment records for the billing period and flag deviations beyond tolerance. | L | FR-I02 | Volume summed from custody events in the billing period. Variance calculated. PASS/FLAG/FAIL based on contract tolerance. |
| E7-04 | As a system, I detect duplicate invoices by matching invoice reference, vendor, amount, and date against historical records. | M | FR-I03 | Duplicate detection runs on invoice creation. Match found → FAIL status, invoice blocked. Alert sent. |
| E7-05 | As an SCT finance user, I can review flagged invoices in a validation queue, see the specific reconciliation failures with expected vs. actual values, and approve or reject the invoice. | L | FR-I04, FR-P05 | Queue shows all flagged invoices. Each row shows rule name, expected, actual, variance. Approve/reject buttons. Actions recorded in audit log. |
| E7-06 | As an SCT finance user, I cannot approve an invoice with a FAIL-status reconciliation result unless I provide a documented override reason. | L | FR-I06 | Approve button disabled on FAIL invoices. Override flow requires resolution note. Override logged. Original FAIL result preserved. |

### E8: Customer Portal

The user-facing application tying everything together — SCT's commercial differentiator.

| ID | Story | Size | Req IDs | Acceptance Criteria |
|----|-------|------|---------|-------------------|
| E8-01 | As an SCT operator, I can see a dashboard with a summary of all customers, open receipts, pending reconciliations, and flagged invoices. | L | FR-P03 | Dashboard loads on login. Cards show counts for key metrics. Click-through to detail views. |
| E8-02 | As a customer user, I can see a dashboard scoped to my own data showing live tank balances, recent receipts, recent shipments, and invoice statuses. | L | FR-P02, FR-P03 | Customer dashboard loads only their data. No other customer data visible. Tank balances, receipt list, shipment list, invoice statuses all present. |
| E8-03 | As any user, I can view a receipt list filterable by date range, material, customer (SCT only), and reconciliation status. | M | FR-P04 | Filter controls work. List updates on filter change. Pagination for large result sets. |
| E8-04 | As any user, I can view an invoice list filterable by date range, customer, and validation status (all, flagged, approved, rejected). | M | FR-P05 | Filter controls work. Status badges (green/amber/red) on each row. Click-through to detail. |
| E8-05 | As any user, I can view a shipment list filterable by date range, material, and carrier. | S | — | List view with filters. Detail view with linked documents. |
| E8-06 | As an SCT operator, I can manage customer portal users — invite, deactivate, and assign to a customer account. | M | FR-P02 | User management page. Invite sends email. User linked to customer. Deactivation prevents login. |
| E8-07 | As any user, reconciliation results are displayed in plain language stating what was compared, expected value, actual value, and whether it passed. | XL | NFR-US02 | Non-technical users can understand the result. No codes or IDs exposed. Example: "Weight cert: 42,150 lbs. Tank gauge: 42,020 lbs. Variance: -0.31%. Status: PASS (tolerance: ±0.5%)." |

### E9: Notifications & Alerts

Pushes reconciliation flags and missing-document alerts to the right people without them needing to check the portal.

| ID | Story | Size | Req IDs | Acceptance Criteria |
|----|-------|------|---------|-------------------|
| E9-01 | As a system, I send an email notification when a reconciliation result is flagged (FLAG or FAIL), identifying the event, rule, and variance. | L | FR-N01, IR-06 | Email sent within 5 minutes. Includes event type, customer, material, rule name, expected, actual, variance. Recipient list configurable per rule type. |
| E9-02 | As a system, I send an email notification when a custody event is held for missing documents, identifying what's missing. | M | FR-N02 | Email lists the event and the specific missing document(s). Sent to the responsible party (configurable). |
| E9-03 | As an SCT operator, I can configure notification recipients per rule type (operations vs. finance vs. customer contact). | M | FR-N01 | Configuration UI in portal. Recipients selectable per rule type. Changes take effect immediately. |
| E9-04 | As a system, I send email via AWS SES with proper bounce and complaint handling. | S | IR-06 | SES configured. Emails delivered. Bounces logged. Complaint handling configured. |

---

## Phase 2 — Core Platform (Weeks 13–24)

### E10: Batch Processing & Yield

Extends the custody chain to cover chemical processing — the step between receipt and shipment where yield reconciliation creates the most value.

| ID | Story | Size | Req IDs | Acceptance Criteria |
|----|-------|------|---------|-------------------|
| E10-01 | As an SCT operator, I can record a batch production run with input materials/quantities, output material/quantity, batch conditions (temperature, operator), and timestamp. | L | FR-B01 | Batch form in portal. CustodyEvent (type=batch) created. Input and output quantities stored. Custody balance adjusted (input decreased, output increased). |
| E10-02 | As a system, I can ingest batch records from SCT's LIMS or batch recording system via API or structured file export. | L | FR-B02, IR-04 | Integration operational. Batch records flow automatically. Manual entry remains as fallback. |
| E10-03 | As a system, I calculate actual yield and compare it against the contracted BoM expected yield, writing a ReconciliationResult. | L | FR-B03 | Yield = output qty / input qty. Compared to BoM. PASS/FLAG/FAIL based on tolerance. Variance percentage stored. |
| E10-04 | As an SCT operator or customer user, I can view yield variance breakdowns showing expected vs. actual quantities and percentages. | M | FR-B04 | Batch detail view shows input, output, expected yield, actual yield, variance. Accessible to authorized customer users. |
| E10-05 | As an SCT operator, I can view a yield trend chart showing actual yield over time per product. | M | FR-P06 | Line chart with time on X axis, yield % on Y axis. Filterable by product. Expected yield shown as a reference line. |
| E10-06 | As a system, invoiced volumes for toll processing are now validated against batch records (not just shipments), providing a more accurate reconciliation. | XL | FR-I02 | Invoice volume validation includes batch output. Reconciliation result reflects the batch-based comparison. |

### E11: Index Pricing & Advanced Contracts

Adds index-linked and concentration-linked pricing support — critical for SCT's enterprise chemical company customers.

| ID | Story | Size | Req IDs | Acceptance Criteria |
|----|-------|------|---------|-------------------|
| E11-01 | As a system, I ingest daily commodity price data from ICIS, OPIS, or Chemical Week via API or data file and store it for reference. | L | IR-05, FR-C05 | Daily pricing data stored. Historical prices retained. Data available by end of day. Missing data flagged for investigation. |
| E11-02 | As an SCT operator, I can configure index-linked pricing on a contract, specifying the index source, formula, and applicable date logic. | M | FR-C05 | Contract form supports index-linked pricing type. Formula configuration (e.g., index + margin, index × multiplier). Date logic: delivery date or invoice date. |
| E11-03 | As a system, I validate index-linked invoices by computing the should-cost price using the published index on the delivery date and the contract formula, and flag any delta. | L | FR-I05 | Should-cost calculated. Delta displayed. PASS/FLAG/FAIL based on tolerance. Should-cost breakdown visible in invoice detail. |
| E11-04 | As a system, I use Claude API to extract structured pricing terms, tolerances, and BoM from uploaded contract PDFs, presenting extracted data for human review before activation. | L | FR-C06 | Contract PDF uploaded → extraction runs → extracted fields displayed for review → SCT staff confirms/edits → contract created. Covers pricing model, tolerances, material references, dates. |
| E11-05 | As an SCT operator, I can configure concentration-linked pricing where the rate adjusts based on delivered material concentration from the CoA. | M | FR-C07, FR-R06 | Pricing formula references CoA concentration. Adjusted rate computed. Applied during invoice validation. |

### E12: Portal Expansion

Adds batch/yield views, contract management, and deeper navigation to the portal.

| ID | Story | Size | Req IDs | Acceptance Criteria |
|----|-------|------|---------|-------------------|
| E12-01 | As any user, I can view a batch list filterable by date, product, and reconciliation status, with click-through to batch detail. | M | FR-P06 | Batch list with filters. Detail view with yield breakdown and linked documents. |
| E12-02 | As an SCT operator, I can view and edit contract details including pricing terms, tolerances, and BoM through the portal. | L | FR-P07 | Contract detail page with structured view. Edit form for SCT ops. Change history tracked and visible. |
| E12-03 | As a customer user, I can view my active contract terms (pricing, tolerances) in the portal as read-only. | M | FR-P07 | Customer sees own contract. Read-only. No edit capability. Pricing terms, tolerances, and BoM displayed. |
| E12-04 | As any user, I can configure notification preferences (immediate vs. daily digest) in my portal settings. | L | FR-N03 | Settings page with notification toggle. Digest mode aggregates alerts and sends once daily at a configurable time. |

---

## Phase 3 — Expansion (Weeks 25–36)

### E13: Inbound Supplier Validation

Addresses SCT's own buying-side problem — validating supplier invoices and delivery accuracy for raw material purchases.

| ID | Story | Size | Req IDs | Acceptance Criteria |
|----|-------|------|---------|-------------------|
| E13-01 | As an SCT operator, I can record inbound supplier deliveries with supplier name, material, delivery ticket quantity, and tank gauge reading. | M | FR-I07 | Supplier receipt form. CustodyEvent created with supplier context. Both delivery ticket and gauge quantities stored. |
| E13-02 | As a system, I compare supplier delivery ticket quantity against SCT's tank gauge reading and flag discrepancies. | L | FR-I07 | Same reconciliation logic as FR-R05 but for SCT's inbound suppliers. Tolerance configurable per supplier contract. |
| E13-03 | As a system, I validate supplier invoices against delivery records, contract terms, and applicable pricing indexes. | L | FR-I07 | Supplier invoice reconciled the same way as toll invoices. Rate, volume, index, and duplicate checks applied. |
| E13-04 | As an SCT finance user, I can review flagged supplier invoices in a separate validation queue from toll customer invoices. | L | FR-I07 | Supplier invoice queue distinct from toll queue. Same approve/reject/override workflow. |
| E13-05 | As a system, I calculate the value gap when delivered concentration is below the contract specification and surface it as a potential credit. | L | FR-R06 | CoA concentration compared to contract spec. Shortfall calculated as (spec - actual) / spec × invoice amount. Value gap displayed on the supplier receipt detail. |

### E14: Analytics & Anomaly Detection

Adds historical analysis and pattern detection to catch systematic issues that individual tolerance checks miss.

| ID | Story | Size | Req IDs | Acceptance Criteria |
|----|-------|------|---------|-------------------|
| E14-01 | As a system, I run nightly anomaly detection across delivery, yield, and invoicing data to identify statistically unusual patterns. | XL | FR-B05 | Nightly batch job runs statistical models (Z-score, Isolation Forest). Anomalies flagged with confidence score. Results visible in portal. |
| E14-02 | As a system, I monitor yield trends per product and flag when actual yield drifts below the historical norm across multiple consecutive batches. | L | FR-B05 | Rolling average calculated. Alert when yield falls below configurable threshold (e.g., 2 standard deviations). Drift alert distinguishable from single-batch variance. |
| E14-03 | As an SCT operator, I can view management dashboards showing variance trends, total savings captured, reconciliation pass rates, and dispute volumes over time. | L | FR-P08 | Dashboard with date range selector. Charts: variance trend, savings, pass/flag/fail distribution, dispute count. Export to CSV. |
| E14-04 | As an SCT operator, I can export reconciliation data and audit trails to CSV or PDF for external reporting. | M | FR-P08 | Export button on key list views. CSV includes all visible columns. PDF formatted for print. |
| E14-05 | As a system, anomaly detection correlates yield variances with input supplier, batch temperature, and operator to suggest investigation paths. | M | — | When yield variance flagged, correlated variables displayed: "Supplier X deliveries show 1.2% lower yield than average" or "Operator Y batches trend 0.8% below." |

### E15: Dispute Resolution & Escalation

Formalizes the process for resolving flagged reconciliation results — tracking them from flag to resolution.

| ID | Story | Size | Req IDs | Acceptance Criteria |
|----|-------|------|---------|-------------------|
| E15-01 | As an SCT operator, I can assign a flagged reconciliation result to a specific user for investigation. | M | — | Assignment dropdown on flagged results. Assignee notified via email. Assignment visible in the queue. |
| E15-02 | As an SCT operator, I can track dispute status (open, investigating, resolved) and add investigation notes to a flagged result. | L | — | Status field on reconciliation results. Notes are append-only (threaded). Status changes logged in audit trail. |
| E15-03 | As a system, I send escalation notifications when a flagged result remains unresolved beyond a configurable time threshold. | L | FR-N04 | Escalation timer configurable per rule type (e.g., 48 hours). Escalation email goes to a broader distribution list. Timer resets if status changes. |
| E15-04 | As a customer user, I can view the resolution status and notes on reconciliation flags related to my materials. | M | — | Customer sees status (open/investigating/resolved) and resolution notes on their flagged events. Cannot edit or assign — read-only. |

---

## Dependency Map

Key dependencies between epics (must be completed before the dependent can start):

```
E1 (Infrastructure) ──→ Everything

E2 (Documents) ──→ E4 (Receipt) ──→ E7 (Invoice)
                 ──→ E6 (Shipment)

E3 (Contracts) ──→ E4 (Receipt)
               ──→ E7 (Invoice)
               ──→ E10 (Batch)

E5 (Storage) ──→ E4 (Receipt, for gauge readings)

E4 + E6 + E7 ──→ E8 (Portal, needs data to display)

E10 (Batch) ──→ E11 (Index Pricing, needs yield baseline)
            ──→ E14 (Analytics)

E7 (Invoice) ──→ E13 (Supplier Validation, same pattern)

E9 (Notifications) can run in parallel with E4–E8
```

## Sprint Sizing Guide

| Phase | Stories | Size Distribution | Suggested Duration | Team Size |
|-------|---------|------------------|--------------------|-----------|
| P1 — Pilot | 52 | 4 XL, 18 L, 20 M, 10 S | 12 weeks (6 sprints) | 3–4 engineers + 1 designer |
| P2 — Core | 15 | 1 XL, 8 L, 6 M | 6 weeks (3 sprints) | 3–4 engineers |
| P3 — Expansion | 14 | 1 XL, 8 L, 5 M | 6 weeks (3 sprints) | 3–4 engineers |

Assumes a team of 3–4 engineers can complete roughly 3–4 L stories or 1 XL + 2 M stories per sprint, with standard overhead (code review, testing, deployment, meetings).
