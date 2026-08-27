# Use-Case Flow Specification

## Use Case: Submit Proof of Delivery & Release Milestone Payment
**Related Requirement:** FR-004
**Primary Actor:** Freight Carrier
**Secondary Actors:** Shipper, Payment Gateway (external system)

---

### Brief Description
A Freight Carrier who has completed a shipment submits electronic proof-of-delivery (e-signature and/or geo-tagged photo). Upon verification, the system automatically releases the escrowed milestone payment to the carrier and notifies the shipper.

---

### Preconditions
1. The carrier has been awarded the freight load (via an accepted bid).
2. The shipment status is "In Transit."
3. Payment for the load has already been placed into escrow by the shipper at the time the bid was accepted.
4. The carrier is authenticated and logged into the platform.

---

### Postconditions
**Success:**
- Shipment status is updated to "Delivered — Payment Released."
- Escrowed funds are transferred to the carrier's linked payment account.
- The shipper receives a delivery confirmation notification with a copy of the proof-of-delivery.
- A transaction record is logged for audit purposes.

**Failure:**
- Shipment status remains "In Transit — Delivery Pending Verification."
- No funds are released.
- Carrier is notified of the rejection reason and prompted to resubmit.

---

### Main Success Scenario
1. The carrier navigates to the active shipment and selects "Submit Proof of Delivery."
2. The system prompts the carrier to capture a geo-tagged photo of the delivered cargo and collect the recipient's e-signature.
3. The carrier submits the proof-of-delivery package.
4. The system validates that the geo-tag falls within the destination radius and that the e-signature field is complete.
5. The system marks the shipment as "Delivered" and timestamps the delivery event.
6. The system sends an automated payment-release instruction to the Payment Gateway for the escrowed milestone amount.
7. The Payment Gateway confirms the transfer within 60 seconds (per NFR-001).
8. The system updates the shipment status to "Delivered — Payment Released" and notifies both the carrier and the shipper.
9. The use case ends successfully.

---

### Alternate Flow A1: Invalid or Incomplete Proof-of-Delivery Submission
**Trigger:** At step 4, validation fails (missing geo-tag, geo-tag outside destination radius, or missing e-signature).

1. The system rejects the submission and displays the specific validation error to the carrier (e.g., "Geo-tag missing" or "Signature required").
2. The shipment status remains "In Transit — Delivery Pending Verification"; no payment is released.
3. The carrier corrects the issue (e.g., recaptures the photo with location services enabled) and resubmits.
4. The flow resumes at step 4 of the Main Success Scenario.
5. If the carrier does not successfully resubmit within 24 hours, the system escalates the shipment to manual review by a platform operator.

---

### Alternate Flow A2 (Optional Extension): Delivery Dispute Raised
**Trigger:** Within 48 hours of proof-of-delivery submission, the shipper (or carrier) raises a delivery dispute (extends this use case per FR-005).

1. The dispute is logged and linked to this delivery record.
2. Any pending payment release is paused.
3. The shipment is escalated to manual review; the use case ends pending dispute resolution.
