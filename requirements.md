# Requirements Table — Inter-City Freight Load Matching Marketplace

**Problem Statement #28 | Smart Cities, Transport & Logistics**
**Actors:** Shipper, Freight Carrier

---

## Functional Requirements

### FR-001 [Priority: High]
**Description:** The system shall allow verified trucking carriers to submit competitive bids on posted freight shipments within a specified auction timeframe.
**Acceptance Criteria:**
- Pass: Carrier bid recorded and shipper notified.
- Fail: Unverified carrier submits bid without valid permits.
**Rationale:** Competitive bidding drives price discovery for shippers while restricting participation to permit-verified carriers protects platform trust and regulatory compliance.

---

### FR-002 [Priority: High]
**Description:** The system shall allow verified shippers to create and publish a freight load posting, including origin, destination, cargo type, weight, and delivery deadline.
**Acceptance Criteria:**
- Pass: Load posting is published with all mandatory fields validated and becomes visible to eligible carriers within 1 minute.
- Fail: Posting with missing mandatory fields (e.g., no destination or weight) is rejected with a validation error.
**Rationale:** A complete, standardized load posting is the entry point of the marketplace; incomplete postings would prevent carriers from making informed bids.

---

### FR-003 [Priority: High]
**Description:** The system shall verify a carrier's operating permits, insurance documents, and safety certification before allowing that carrier to submit any bid (invoked as part of the bid submission flow).
**Acceptance Criteria:**
- Pass: Carrier with valid, non-expired permits and insurance is allowed to proceed to bid submission.
- Fail: Carrier with expired or missing documentation is blocked and shown a re-verification prompt.
**Rationale:** Automated credential verification is a compliance gate reused every time a bid is placed, making it a natural shared/included behavior rather than a standalone use case.

---

### FR-004 [Priority: High]
**Description:** The system shall allow a carrier to submit electronic proof-of-delivery (e-signature and/or geo-tagged photo) upon shipment completion, triggering automated milestone payment release from escrow to the carrier.
**Acceptance Criteria:**
- Pass: Proof-of-delivery is submitted, shipper is notified, and escrowed payment is released to the carrier's account.
- Fail: Proof-of-delivery submitted without required geo-tag/signature is rejected and payment is not released.
**Rationale:** Automating payment release on verified delivery removes manual reconciliation delays and is the core value proposition (trust + speed) of the marketplace.

---

### FR-005 [Priority: Medium]
**Description:** The system shall allow either party (shipper or carrier) to raise a delivery dispute (e.g., damaged cargo, late delivery) within 48 hours of proof-of-delivery submission, which shall pause any pending payment release and escalate the shipment to manual review.
**Acceptance Criteria:**
- Pass: Dispute raised within the 48-hour window halts automatic payment release and creates a review ticket visible to both parties.
- Fail: Dispute raised after the 48-hour window is rejected with an "outside dispute window" message.
**Rationale:** Extends the standard delivery flow only in the exceptional case of a disagreement, providing a fair, auditable resolution path without slowing down the default (undisputed) transaction path.

---

## Non-Functional Requirements

### NFR-001 [Type: Performance & Security]
**Description:** Milestone payments held in escrow shall disburse automatically within 60 seconds of verified electronic proof-of-delivery submission.
**Acceptance Criteria:** Pass: Benchmarking tests confirm target latency and security standards under simulated peak load.
**Rationale:** Fast, secure payment settlement is a key differentiator for carrier trust and adoption; delays directly harm carrier cash flow and platform credibility.

---

### NFR-002 [Type: Availability & Scalability]
**Description:** The freight matching and bidding platform shall maintain 99.9% uptime and support at least 5,000 concurrent active bid auctions without degradation in bid-submission response time (< 2 seconds per request).
**Acceptance Criteria:** Pass: Load testing confirms 99.9% uptime over a 30-day simulation window and sub-2-second bid response times at 5,000 concurrent auctions; Fail: Response time exceeds 2 seconds or uptime drops below target under simulated load.
**Rationale:** As a B2B marketplace connecting time-sensitive freight with carriers, downtime or slow bidding directly translates to missed shipment deadlines and lost trust from both shippers and carriers.
