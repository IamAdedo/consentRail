# Product Requirements Document (PRD): ConsentRail

| Field | Detail |
| :--- | :--- |
| **Product Name** | **ConsentRail** |
| **Version** | `v1.0.0-mvp` |
| **Category** | Fintech / Programmable Escrow & Double-Entry Settlement Engine |
| **Target Environment** | Informal social commerce (WhatsApp & Instagram DMs) in Nigeria |
| **Core Guarantee** | Zero-sum double-entry accounting, idempotent payment webhooks, and strictly guarded single-settlement state transitions |

---

## 1. Executive Summary & Problem Statement
A massive share of daily retail in Nigeria closes directly inside WhatsApp and Instagram DMs. Because there is no shared settlement layer, transactions rely on blind bank transfers: buyers risk paying for items that never arrive or don't match photos, while sellers waste hours manually checking transfer screenshots, reconciling bank alerts, and defending against fake payment receipts.

**ConsentRail** is a chat-native, escrow-lite payment coordination engine. A seller creates a single mobile-first checkout link defining the item, price, delivery window, and release terms. Funds are collected into a held escrow ledger via virtual account transfer (**Monnify / Paystack**), released atomically only when the buyer confirms receipt via a **4-digit OTP** or tap-to-release action, and protected by an automated timeout/dispute state machine if delivery stalls.

---

## 2. Goals & Non-Goals

### Goals (V1)
* **Frictionless Chat-to-Checkout:** Generate shareable payment links (`pay.consentrail.ng/:code`) in under 15 seconds with zero buyer app download required.
* **Bank-Grade Ledger Integrity:** Implement strict **double-entry accounting** so every kobo held, settled, fee-deducted, or refunded balances to zero.
* **Atomic Settlement & Idempotency:** Guarantee that concurrent webhook retries, double taps, or race conditions between buyer release and timeout expiry never produce a double payout or silent fund loss.
* **Evidence-Backed Dispute Hold:** Automatically transition expired unconfirmed orders into `DISPUTE_HOLD` with timestamped terms, payment references, and dispatch proof.

### Non-Goals (V1)
* Building a consumer marketplace, search directory, or in-app chat system.
* Holding customer funds directly as a licensed deposit-taking bank (production relies on licensed PSP/settlement partners; V1 focuses on the coordination engine, ledger, and pluggable PSP adapter).
* Automated arbitration/AI dispute judging (V1 routes `DISPUTE_HOLD` cases to a clean admin resolution queue).

---

## 3. Target Users & Core Jobs-to-be-Done
1. **Social Commerce Sellers (IG/WhatsApp Vendors):** Need to eliminate fake-receipt scams, lock in buyer commitment before dispatching a rider, and receive automatic settlement payouts without chasing screenshots.
2. **Online Buyers:** Need assurance that money isn't handed to an unverified seller's personal account before the item arrives and passes inspection.
3. **Dispatch Riders / Couriers:** Need a simple 4-digit OTP handoff step at the doorstep so proof of delivery is recorded immediately without lengthy calls.

---

## 4. Functional Requirements

### Module A: Payment Link & Order State Machine
* **FR-A1 (Link Creation):** Sellers specify item title, agreed price (in minor units / **kobo**), delivery window (e.g., 6h, 24h, 48h), optional dispatch proof requirement, and payout bank details.
* **FR-A2 (Strict State Transitions):** Every order moves strictly through an explicit finite state machine:
  * `CREATED` → `AWAITING_PAYMENT` → `FUNDED_HELD` → `DISPATCHED` → `SETTLED`
  * Alternate terminal/hold branches: `AWAITING_PAYMENT` → `EXPIRED`; `FUNDED_HELD` / `DISPATCHED` → `DISPUTE_HOLD` → (`SETTLED` | `REFUNDED`).
  * Any invalid transition (e.g., `CREATED` → `SETTLED` or `REFUNDED` → `SETTLED`) is rejected at the API and database boundary.
* **FR-A3 (OTP Generation):** Upon entering `FUNDED_HELD`, the system generates a cryptographically random 4-digit **release OTP** visible *only* to the buyer (and stores only its salted hash server-side).

### Module B: Payments Adapter & Idempotent Webhooks
* **FR-B1 (Virtual Account Checkout):** Generates a dedicated, expiring dynamic virtual account/reference per order via a pluggable PSP interface (`PaymentProvider`: `MonnifyAdapter`, `PaystackAdapter`, and `MockAdapter` for deterministic TDD).
* **FR-B2 (Webhook Signature & Replay Protection):** Every inbound webhook verifies HMAC-SHA512/SHA256 signatures, records the `provider_event_id` in a uniquely constrained `webhook_events` table, and returns `200 OK` safely on duplicate deliveries without re-executing ledger postings.

### Module C: Proof-of-Delivery, Settlement & Disputes
* **FR-C1 (Dispatch Mark & Evidence):** Seller marks the order `DISPATCHED` and optionally attaches a dispatch photo/waybill reference with server-side timestamp.
* **FR-C2 (Atomic OTP Release):** Buyer submits the 4-digit OTP (or taps confirm via signed buyer session link). Inside a single PostgreSQL transaction using `SELECT ... FOR UPDATE`, the engine verifies the order is in `FUNDED_HELD` or `DISPATCHED`, verifies the OTP hash, posts double-entry settlement journals (seller payout + platform fee), flips state to `SETTLED`, and enqueues the outbound transfer job.
* **FR-C3 (Expiry & Dispute Worker):** A scheduled worker polls orders where `delivery_deadline_at < NOW()` and state is still `FUNDED_HELD` or `DISPATCHED`. Using the same row-level lock, it transitions them cleanly to `DISPUTE_HOLD` and locks automatic seller release until resolved.

---

## 5. Non-Functional Requirements & Security
* **Integer-Only Money Math:** All monetary values are stored and calculated strictly as `BIGINT` minor units (**kobo**) — floating-point types are banned.
* **Concurrency & Locking:** All state transitions and ledger writes acquire row-level locks (`SELECT ... FOR UPDATE`) on the target `orders` row to prevent race conditions between simultaneous `release`, `refund`, and `expiry` workers.
* **Performance Targets:** Checkout link load less than 800 ms on 3G; webhook ingestion and atomic state transition less than 300 ms (p95).
* **Auditability:** Immutable `journal_entries` and `order_events` tables (no `UPDATE` or `DELETE` permitted by the application database role).

---

## 6. Technical Architecture & Core Invariants

### Recommended Stack
* **Web / Mobile Checkout UI:** Next.js App Router, TypeScript, Tailwind CSS.
* **API & Background Workers:** Node.js/TypeScript Route Handlers (or dedicated worker process) with structured audit logging and Redis/PostgreSQL job queue for outbound transfers.
* **Database:** PostgreSQL (enforcing foreign keys, `CHECK` constraints, unique idempotency keys, and row-level locking).
* **Payments Layer:** Pluggable adapter supporting Monnify / Paystack virtual accounts + `MockAdapter` for local simulation.

### Core Schema (High-Level)
* `orders` (`id`, `code`, `seller_id`, `buyer_contact`, `item_title`, `amount_kobo`, `fee_kobo`, `status`, `otp_hash`, `delivery_deadline_at`, `version`, `created_at`)
* `ledger_accounts` (`id`, `owner_type` [`escrow_pool`, `seller`, `platform_fee`, `refund_clearing`], `owner_id`, `currency`)
* `journal_transactions` (`id`, `order_id`, `idempotency_key` UNIQUE, `tx_type`, `created_at`)
* `journal_entries` (`id`, `transaction_id`, `account_id`, `direction` [`DEBIT` | `CREDIT`], `amount_kobo` CHECK > 0)
* `webhook_events` (`id`, `provider`, `provider_event_id` UNIQUE, `signature_valid`, `processed_at`, `raw_payload_json`)
* `order_events` (`id`, `order_id`, `from_status`, `to_status`, `actor`, `reason`, `metadata_json`, `created_at`)

### Non-Negotiable Testable Invariants (TDD Targets)
1. **Invariant 1 (Zero-Sum Double Entry):** *For every `journal_transaction` (and globally across the ledger), $\sum \text{DEBIT} - \sum \text{CREDIT} = 0$ in exact `BIGINT` kobo.*
2. **Invariant 2 (Single Terminal Settlement):** *Under N concurrent `release` / `refund` / `expiry` requests against the same `order_id`, at most one terminal transition (`SETTLED` or `REFUNDED`) succeeds, and at most one payout journal transaction is created.*
3. **Invariant 3 (Webhook Idempotency):** *Replaying the exact same signed payment webhook 10 times produces exactly one `FUNDED_HELD` transition and one escrow credit journal.*

---

## 7. Success Metrics (Pilot Phase)
* **Zero Reconciliation Drift:** 0 kobo discrepancy between internal `journal_entries` and settlement provider logs across all pilot orders.
* **Checkout Completion Time:** Median time from link open to virtual account transfer confirmation under 2 minutes.
* **Dispute Resolution Clarity:** 100% of `DISPUTE_HOLD` orders contain complete timestamped evidence (agreed terms, payment reference, delivery deadline, and dispatch proof if provided).

---

## 8. Two-Week MVP Roadmap
* **Days 1–3 (Double-Entry Core & Invariants):** PostgreSQL schema (`orders`, `ledger_accounts`, `journal_transactions`, `journal_entries`, `order_events`), state-machine transition guard, and automated TDD suite verifying Invariant 1.
* **Days 4–7 (Payments Adapter & Webhook Idempotency):** Build `MockAdapter` + Monnify/Paystack webhook handler with signature verification, `webhook_events` deduplication, and concurrency tests verifying Invariants 2 & 3.
* **Days 8–10 (Next.js Chat-Native Flow):** Seller link generator, ultra-fast mobile buyer checkout page, OTP reveal screen, and seller dispatch proof upload.
* **Days 11–14 (Expiry Worker, Admin & Demo Harness):** Timeout worker transitioning overdue orders to `DISPUTE_HOLD`, minimal admin resolution view, and a scripted race-condition demo firing concurrent webhooks/releases against a live local database.
