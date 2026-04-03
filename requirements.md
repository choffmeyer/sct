# Customer Material Custody Platform — Requirements Document

**Version:** 1.0
**Date:** April 3, 2026
**Status:** Draft
**Design Reference:** High-Level Design v2 (Single-Tenant, SCT)

---

## 1. Overview

This document defines the functional and non-functional requirements for the Customer Material Custody Platform — a single-tenant application built for South Coast Terminals (SCT) that automates reconciliation of bulk specialty chemical receipt, processing, yield, and invoicing.

Requirements are prioritized by delivery phase:

| Priority | Phase | Scope |
|----------|-------|-------|
| **P1** | Pilot (Weeks 1–12) | Terminalling & transloading, one customer relationship |
| **P2** | Core Platform (Weeks 13–24) | Full custody chain including batch/yield |
| **P3** | Expansion (Weeks 25–36) | Inbound supplier validation + analytics |

Each requirement includes an ID, priority, description, and acceptance criteria.

---

## 2. Functional Requirements

### 2.1 Contract Management

| ID | Priority | Requirement | Acceptance Criteria |
|----|----------|-------------|-------------------|
| FR-C01 | P1 | The system shall allow SCT staff to create and manage customer contracts with effective dates, expiry dates, and service terms. | Contracts can be created, edited, and deactivated. Only one active contract per customer-material combination at a time. |
| FR-C02 | P1 | The system shall store structured pricing terms for each contract, supporting fixed-rate, per-unit, and tiered pricing models. | Pricing model stored as structured data. The reconciliation engine can evaluate invoiced rates against the stored model. |
| FR-C03 | P1 | The system shall store configurable tolerance thresholds per contract for receipt variance, volume matching, and yield. | Tolerances are editable by SCT ops staff. Default values are provided but overridable per contract. |
| FR-C04 | P1 | The system shall store the contracted bill of materials (BoM) specifying expected input-to-output yield ratios per product. | BoM data is structured and available to the yield reconciliation engine. |
| FR-C05 | P2 | The system shall support index-linked pricing models that reference external commodity price benchmarks (ICIS, OPIS) with configurable formulas. | Index-linked contracts calculate the should-cost price based on the published index value for the delivery date. |
| FR-C06 | P2 | The system shall use AI (Claude API) to extract structured pricing terms, tolerances, and BoM data from uploaded contract PDFs, with extracted data flagged for human review before activation. | Contract PDF uploaded → structured data extracted → SCT staff reviews and confirms or edits → contract activated. Extraction covers pricing model, tolerance ranges, material references, and effective dates. |
| FR-C07 | P2 | The system shall support concentration-linked pricing where the invoiced price varies based on delivered material concentration. | Pricing formula references concentration from the Certificate of Analysis. System computes the adjusted rate. |

### 2.2 Receipt (Inbound Material)

| ID | Priority | Requirement | Acceptance Criteria |
|----|----------|-------------|-------------------|
| FR-R01 | P1 | The system shall record inbound material receipts, capturing material type, customer, quantity (from weight certificate), carrier, vehicle ID, and timestamp. | Receipt record created with all required fields. Associated with the correct customer and material. |
| FR-R02 | P1 | The system shall accept weight certificate documents (PDF or image) via upload, email ingestion, or S3 file drop. | Documents received through any of the three channels are stored in S3 and linked to the receipt record. |
| FR-R03 | P1 | The system shall use AI (Claude API) to extract structured fields from weight certificate documents, including material name, gross/tare/net weight, carrier, date, and supplier reference. | Extraction runs automatically on document upload. Extracted fields populate the receipt record. Confidence scores are surfaced. Low-confidence extractions are flagged for manual review. |
| FR-R04 | P1 | The system shall capture tank gauge readings at the time of receipt to establish an independent measurement of received quantity. | Tank gauge reading recorded with timestamp. Source gauge identified. |
| FR-R05 | P1 | The system shall automatically compare the weight certificate quantity against the tank gauge quantity and evaluate the variance against the contract's configured tolerance. | Reconciliation result written: PASS if within tolerance, FLAG if above tolerance, FAIL if above a critical threshold. Variance amount and percentage recorded. |
| FR-R06 | P2 | The system shall accept Certificates of Analysis (CoA) for inbound materials and extract concentration, purity, and specification data. | CoA parsed. Concentration and spec values stored against the receipt. Available for concentration validation rules. |

### 2.3 Storage (Tank Inventory)

| ID | Priority | Requirement | Acceptance Criteria |
|----|----------|-------------|-------------------|
| FR-S01 | P1 | The system shall poll tank gauge instrumentation on a configurable schedule (default: every 5 minutes) and record tank level readings. | Readings stored with tank ID, timestamp, level, and calculated volume. Polling frequency configurable per tank. |
| FR-S02 | P1 | The system shall calculate and display a live custody balance per customer per material, representing the quantity of each customer's material currently held at SCT. | Dashboard shows current balance. Balance updated on receipt, batch, and shipment events. Running total is auditable. |
| FR-S03 | P1 | The system shall support multiple tank gauge protocols including Modbus/TCP, OPC-UA, and REST APIs for common instrumentation vendors (Endress+Hauser, Varec, Motherwell). | At least one protocol operational in pilot. Additional protocols added as needed for specific equipment. |
| FR-S04 | P1 | The system shall flag unexpected inventory drops that do not correspond to a recorded batch or shipment event. | Alert generated when a tank level decreases by more than a configurable threshold without an associated custody event. |

### 2.4 Batch Processing & Yield

| ID | Priority | Requirement | Acceptance Criteria |
|----|----------|-------------|-------------------|
| FR-B01 | P2 | The system shall record batch production records including input materials and quantities, output material and quantity, batch conditions (temperature, operator), and timestamp. | Batch record created with all fields. Linked to the correct customer and contract. |
| FR-B02 | P2 | The system shall accept batch data via LIMS API integration or manual entry through the portal. | Both input methods produce the same structured batch record. Manual entry has validation rules. |
| FR-B03 | P2 | The system shall calculate actual yield (output quantity / input quantity) and compare it against the contracted BoM expected yield, evaluating variance against the configured tolerance. | Yield variance percentage calculated and stored. Reconciliation result written: PASS, FLAG, or FAIL. |
| FR-B04 | P2 | The system shall display yield variance breakdowns showing the expected vs. actual quantities, variance amount, and variance percentage for each batch. | Yield data visible on the batch detail view and in the customer portal for authorized users. |
| FR-B05 | P3 | The system shall monitor yield trends over time per product and flag when actual yield drifts below the historical norm across multiple consecutive batches. | Drift detection runs on a nightly schedule. Alert generated when a product's rolling average yield falls below a configurable threshold (e.g., 2 standard deviations below the mean). |

### 2.5 Shipment (Outbound Material)

| ID | Priority | Requirement | Acceptance Criteria |
|----|----------|-------------|-------------------|
| FR-SH01 | P1 | The system shall record outbound shipments including material, customer, shipped quantity, carrier, BOL number, destination, and timestamp. | Shipment record created with all fields. Custody balance adjusted downward by shipped quantity. |
| FR-SH02 | P1 | The system shall accept Bill of Lading (BOL) documents and use AI (Claude API) to extract shipment details. | BOL uploaded → structured fields extracted → shipment record populated. Flagged for review if confidence is low. |
| FR-SH03 | P1 | The system shall compare shipped quantity against the customer's order quantity and flag discrepancies. | Reconciliation result written if shipped quantity deviates from ordered quantity beyond tolerance. |

### 2.6 Invoice Reconciliation

| ID | Priority | Requirement | Acceptance Criteria |
|----|----------|-------------|-------------------|
| FR-I01 | P1 | The system shall accept toll processing invoices (from SCT's billing system or manual entry) and validate the invoiced rate against the contract rate. | Invoiced rate compared to contract rate. Exact match required. Any delta flagged with the specific amount. |
| FR-I02 | P1 | The system shall validate the invoiced volume against the sum of batch production and/or shipment records for the billing period. | Invoiced volume compared to recorded volumes. Variance evaluated against tolerance. |
| FR-I03 | P1 | The system shall detect duplicate invoices by comparing invoice reference number, vendor, amount, and date against historical records. | Duplicate flagged and blocked from approval. Alert sent to SCT finance. |
| FR-I04 | P1 | The system shall provide an invoice validation queue where SCT finance staff can review flagged invoices, see the specific reconciliation failures, and approve or reject. | Queue displays all flagged invoices with reconciliation details. Approve/reject actions recorded with user and timestamp. |
| FR-I05 | P2 | The system shall validate index-linked invoice pricing by computing the should-cost price using the published commodity index value on the delivery date and the contract's pricing formula. | Should-cost calculated. Delta between should-cost and invoiced price displayed. FLAG or FAIL based on tolerance. |
| FR-I06 | P1 | The system shall block invoices with FAIL-status reconciliation results from being approved until the failure is resolved or overridden with a documented reason. | FAIL-status invoices cannot be approved without an override. Override requires a resolution note. Override logged in the audit trail. |
| FR-I07 | P3 | The system shall support inbound supplier invoice reconciliation, validating supplier invoices for raw materials purchased by SCT against delivery records, contract terms, and pricing indexes. | Same reconciliation logic applied to SCT's own supplier invoices. Supplier invoice queue separate from toll customer queue. |

### 2.7 Document Processing

| ID | Priority | Requirement | Acceptance Criteria |
|----|----------|-------------|-------------------|
| FR-D01 | P1 | The system shall accept documents via three channels: manual upload through the portal, email attachment ingestion, and S3 file drop. | All three channels operational. Documents stored in S3 with metadata (source channel, timestamp, uploader). |
| FR-D02 | P1 | The system shall automatically classify incoming documents by type (weight certificate, BOL, CoA, invoice, contract) and route them to the appropriate processing pipeline. | Classification accuracy target: >90%. Misclassified documents routed to a manual review queue. |
| FR-D03 | P1 | The system shall use AI (Claude API) to extract structured data from documents, handling variability in supplier-specific layouts, handwritten annotations, and non-standard table formats. | Extraction accuracy target: >95% on key fields (quantity, material, date, reference number). Confidence scores attached to each extracted field. |
| FR-D04 | P1 | The system shall provide a document review interface where users can see the original document alongside the extracted data and correct any errors. | Side-by-side view. Edit capability on extracted fields. Corrections saved and used to improve future extraction accuracy. |
| FR-D05 | P1 | The system shall enforce completeness requirements, holding custody events in PENDING status until all required documents are attached (e.g., a receipt requires a weight certificate). | Configurable required-document rules per event type. PENDING events visible in the portal with clear indication of what's missing. |

### 2.8 Customer Portal

| ID | Priority | Requirement | Acceptance Criteria |
|----|----------|-------------|-------------------|
| FR-P01 | P1 | The system shall provide a web-based portal accessible to SCT staff and authorized chemical company customer users. | Portal loads in modern browsers (Chrome, Edge, Safari). Responsive for desktop use. |
| FR-P02 | P1 | The system shall enforce role-based access: SCT Operations (full read/write), SCT Finance (invoices and reconciliation), Customer users (read-only, own data only). | Customer users cannot see other customers' data. SCT Finance cannot modify operational data. Access rules enforced at the API layer. |
| FR-P03 | P1 | The portal shall display a dashboard showing live tank balances by customer and material, with no manual request required. | Dashboard loads current balances automatically. Refresh interval configurable (default: 5 minutes). |
| FR-P04 | P1 | The portal shall display receipt history with weight certificate details, tank gauge readings, and reconciliation results. | Receipt list filterable by date range, material, and reconciliation status. Detail view shows all associated data and documents. |
| FR-P05 | P1 | The portal shall display an invoice validation queue with reconciliation details and approve/reject actions for authorized users. | Queue shows flagged invoices with clear variance explanations. Approve/reject buttons for SCT Finance role. |
| FR-P06 | P2 | The portal shall display batch history with yield data, variance analysis, and trend visualization. | Batch list with yield percentage column. Detail view shows input/output breakdown. Trend chart shows yield over time per product. |
| FR-P07 | P2 | The portal shall display contract details including pricing terms, tolerances, and BoM, with the ability for SCT staff to edit. | Contract viewer shows structured terms. Edit form for SCT ops. Change history tracked. |
| FR-P08 | P3 | The portal shall provide management dashboards showing variance trends, savings captured, reconciliation KPIs, and dispute resolution metrics. | Dashboard with configurable date ranges. Export to CSV or PDF. |

### 2.9 Notifications & Alerts

| ID | Priority | Requirement | Acceptance Criteria |
|----|----------|-------------|-------------------|
| FR-N01 | P1 | The system shall send email notifications when a reconciliation result is flagged (FLAG or FAIL), identifying the event, the rule that failed, and the variance. | Email sent within 5 minutes of the flag. Recipients configurable per rule type (ops vs. finance vs. customer). |
| FR-N02 | P1 | The system shall send email notifications for completeness holds (missing required documents). | Email identifies the event and the specific missing document(s). Sent to the responsible party. |
| FR-N03 | P2 | The system shall support configurable notification preferences per user (immediate vs. daily digest). | Users can toggle between real-time and digest modes in portal settings. |
| FR-N04 | P3 | The system shall send escalation notifications when a flagged reconciliation result remains unresolved beyond a configurable time threshold. | Escalation timer configurable per rule. Escalation email goes to a broader distribution than the initial alert. |

---

## 3. Non-Functional Requirements

### 3.1 Performance

| ID | Priority | Requirement | Acceptance Criteria |
|----|----------|-------------|-------------------|
| NFR-PE01 | P1 | Portal pages shall load within 3 seconds under normal operating conditions. | Measured at the 95th percentile. Tested with realistic data volumes. |
| NFR-PE02 | P1 | Tank gauge polling shall execute within the configured interval without drift or missed readings. | No more than 1% missed readings per day under normal network conditions. |
| NFR-PE03 | P1 | Document AI extraction shall complete within 30 seconds per document. | Measured from upload to structured data available. Excludes queue wait time. |
| NFR-PE04 | P1 | Reconciliation rules shall evaluate within 5 seconds of a custody event being created. | Measured from event creation to reconciliation result written. |
| NFR-PE05 | P2 | The system shall support up to 500 custody events per day without performance degradation. | Load tested at 2x expected volume (1,000 events/day) with no degradation. |

### 3.2 Availability & Reliability

| ID | Priority | Requirement | Acceptance Criteria |
|----|----------|-------------|-------------------|
| NFR-AV01 | P1 | The system shall target 99.5% uptime during business hours (6 AM – 8 PM CT, Monday–Friday). | Measured monthly. Excludes planned maintenance windows communicated 48 hours in advance. |
| NFR-AV02 | P1 | The system shall use Multi-AZ database deployment with automated failover. | RDS Multi-AZ configured. Failover tested during staging. Recovery time under 5 minutes. |
| NFR-AV03 | P1 | Failed custody events (ingestion or reconciliation failures) shall be captured in a dead-letter queue for investigation and replay. | No events silently dropped. Failed events visible in an admin interface with error details. Replay capability available. |
| NFR-AV04 | P1 | Database backups shall run daily with a minimum 14-day retention period. | Automated RDS backups verified. Point-in-time recovery tested in staging. |
| NFR-AV05 | P1 | Document storage (S3) shall have versioning enabled to prevent accidental deletion or overwrite. | S3 versioning confirmed active. Deleted documents recoverable. |

### 3.3 Security

| ID | Priority | Requirement | Acceptance Criteria |
|----|----------|-------------|-------------------|
| NFR-SE01 | P1 | All data in transit shall be encrypted using TLS 1.3. | Enforced on all API endpoints and portal traffic. HTTP requests redirected to HTTPS. |
| NFR-SE02 | P1 | All data at rest shall be encrypted using AES-256 (RDS encryption, S3 server-side encryption). | Encryption enabled on all storage resources. Verified in infrastructure configuration. |
| NFR-SE03 | P1 | User authentication shall support SSO (SAML 2.0 or OIDC) for SCT staff and email/password with optional MFA for customer portal users. | SSO integration tested with SCT's identity provider. MFA enrollment flow functional. |
| NFR-SE04 | P1 | API access shall be authenticated and authorized, with customer users restricted to their own data at the query level. | No API endpoint returns data for a customer other than the authenticated user's customer. Verified by automated tests. |
| NFR-SE05 | P1 | The system shall maintain an immutable, append-only audit log recording all data modifications, user actions, and reconciliation decisions. | Audit log queryable by user, date range, and action type. Log entries cannot be edited or deleted. |
| NFR-SE06 | P2 | The system shall be designed to support a SOC 2 Type II audit within 12 months of production launch. | Security controls documented. Evidence collection processes in place. No blocking gaps identified in a readiness assessment. |

### 3.4 Data Integrity

| ID | Priority | Requirement | Acceptance Criteria |
|----|----------|-------------|-------------------|
| NFR-DI01 | P1 | All reconciliation results shall be immutable once written. Resolutions and overrides are recorded as separate entries, not modifications. | Original reconciliation result preserved. Resolution note and user recorded alongside, not overwriting. |
| NFR-DI02 | P1 | Custody balances shall be derivable from the complete event history — no balance can exist without a traceable chain of receipts, batches, and shipments. | Balance recalculation from event history matches the stored running balance. Verified by automated integrity check. |
| NFR-DI03 | P1 | All uploaded documents shall be stored with a content hash to detect tampering or corruption. | SHA-256 hash stored at upload time. Hash verification available on demand. |

### 3.5 Usability

| ID | Priority | Requirement | Acceptance Criteria |
|----|----------|-------------|-------------------|
| NFR-US01 | P1 | The portal shall be usable without training for basic tasks (viewing tank balances, reviewing receipts, checking invoice status). | Tested with a representative SCT operations user. Core tasks completed without instruction. |
| NFR-US02 | P1 | Reconciliation results shall display in plain language (not codes), clearly stating what was compared, what the expected value was, what the actual value was, and whether it passed. | Non-technical users can understand the reconciliation outcome without referring to documentation. |

---

## 4. Integration Requirements

| ID | Priority | Requirement | Acceptance Criteria |
|----|----------|-------------|-------------------|
| IR-01 | P1 | The system shall integrate with on-site tank gauge instrumentation via Modbus/TCP or REST API. | Live readings flowing from at least one gauge type in the pilot facility. |
| IR-02 | P1 | The system shall integrate with Claude API (Anthropic) for document intelligence and contract extraction. | API calls functional. Extraction results returned within SLA. Fallback to manual entry if API is unavailable. |
| IR-03 | P2 | The system shall integrate with SCT's ERP system to synchronize purchase orders, contract data, and invoicing records. | Bi-directional or one-way sync (direction determined during implementation). Scheduled sync with configurable frequency. |
| IR-04 | P2 | The system shall integrate with LIMS or batch record systems to ingest production data. | API or structured file export from SCT's batch recording system. Batch records flowing into the platform automatically. |
| IR-05 | P2 | The system shall ingest daily commodity price data from ICIS, OPIS, or Chemical Week via API or data file. | Daily pricing data available by end-of-day. Historical prices stored for audit purposes. |
| IR-06 | P1 | The system shall send notification emails via AWS SES or equivalent email delivery service. | Emails delivered reliably. Bounce and complaint handling configured. |

---

## 5. Constraints & Assumptions

### Constraints

1. **Single-tenant deployment.** The platform is built for SCT only. Multi-tenancy is not a requirement and should not influence architectural decisions.
2. **SCT's existing instrumentation is sufficient.** Radar level gauges, on-site scales, and dedicated piping are already in place. No new hardware is required for the pilot.
3. **No real-time financial transactions.** The platform validates invoices; it does not generate, send, or pay them. Invoice approval/rejection is a workflow action, not a financial transaction.
4. **AI is enhancement, not foundation.** All reconciliation logic must function with manually entered data if AI extraction is unavailable. AI improves speed and accuracy but is not a single point of failure.

### Assumptions

1. SCT's ISO 9001 quality system means batch records, sample retention, and traceability documentation already exist in structured or semi-structured form.
2. At least one chemical company customer will participate in the pilot and provide access to their contract terms and order data.
3. SCT's IT team can provide network access to tank gauge instrumentation for the platform to poll.
4. The pilot facility has reliable internet connectivity for cloud-based operation.
5. SCT staff will be available for contract onboarding (entering or reviewing extracted contract terms) during the pilot phase.

---

## 6. Out of Scope

The following are explicitly excluded from all three phases:

- Multi-tenant architecture or onboarding of other toll manufacturers
- Mobile application (portal is web-only)
- Invoice generation or payment processing
- ERP replacement (the platform complements, not replaces, SCT's existing systems)
- Regulatory submission or FDA compliance documentation
- Real-time financial trading or hedging based on pricing data

---

## 7. Traceability Matrix

| Custody Chain Stage | Functional Requirements | Reconciliation Rules | Phase |
|--------------------|-----------------------|---------------------|-------|
| Contract | FR-C01 through FR-C07 | — | P1/P2 |
| Receipt | FR-R01 through FR-R06 | Receipt variance (FR-R05), Concentration (FR-R06) | P1/P2 |
| Storage | FR-S01 through FR-S04 | Unexpected drop alert (FR-S04) | P1 |
| Batch / Yield | FR-B01 through FR-B05 | Yield variance (FR-B03), Drift detection (FR-B05) | P2/P3 |
| Shipment | FR-SH01 through FR-SH03 | Order quantity match (FR-SH03) | P1 |
| Invoice | FR-I01 through FR-I07 | Rate, volume, duplicate, index, supplier (FR-I01–I07) | P1/P2/P3 |
| Cross-cutting | FR-D01–D05, FR-P01–P08, FR-N01–N04 | Completeness check (FR-D05) | P1/P2/P3 |
