# Inter-City Freight Load Matching Marketplace

**PES University — Dept. of CSE | Lab 1: Requirements Engineering & UML Use-Case Modelling**
**Problem Statement #28 | Smart Cities, Transport & Logistics**

## Overview
A B2B freight brokerage exchange where commercial shippers post cargo loads and trucking carriers submit bids, with automated milestone payment release upon proof-of-delivery sign-off.

**Target Stakeholders / Actors:** Shipper, Freight Carrier

## Repository Contents

| Deliverable | File |
|---|---|
| Requirements Table (5 FR + 2 NFR) | [`requirements/requirements.md`](requirements/requirements.md) |
| UML Use-Case Diagram | [`diagrams/use_case_diagram.svg`](diagrams/use_case_diagram.svg) |
| Use-Case Flow Specification | [`docs/use_case_flow_spec.md`](docs/use_case_flow_spec.md) |

## Use-Case Diagram Preview

![Use Case Diagram](diagrams/use_case_diagram.svg)

The diagram models the **Shipper**, **Freight Carrier**, and external **Payment Gateway** actors, with:
- an **«include»** relationship: *Submit Bid* includes *Verify Carrier Credentials*
- an **«extend»** relationship: *Raise Delivery Dispute* extends *Submit Proof of Delivery*
