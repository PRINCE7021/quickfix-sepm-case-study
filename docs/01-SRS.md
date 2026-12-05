# Deliverable 1: IEEE 830-Style Software Requirements Specification (SRS)

**Project:** QuickFix — Home Services Booking Marketplace (Case Study No. 62)  
**Subject:** Software Engineering & Project Management (B.Tech CSE 2025–29, Semester III)  
**Institution:** ITM Skills University, Kharghar, Navi Mumbai  
**Prepared By:** Prince Singh (Roll No. `150096725168`)  
**Role:** Senior IT Project Manager & Software Engineering Consultant  
**Target Client:** QuickFix Home Services (Nagpur Operations) | **Agency Baseline:** ₹18,00,000 Fixed-Price / 20 Weeks  

---

## 1. Introduction & Product Scope

### 1.1 Purpose
This Software Requirements Specification (SRS) follows the **IEEE Std 830-1998** structure to establish a complete, unambiguous, and contractually enforceable baseline for the **QuickFix Home Services Booking Marketplace**. Because the business owner has no prior software project management experience and is outsourcing engineering to an external agency under a **₹18,00,000 / 20-week fixed-price contract**, this SRS serves as the primary **Milestone 1 (Week 3, ₹1,80,000)** acceptance artifact. Every requirement is uniquely identified, quantitatively verifiable, prioritized via MoSCoW, and traced end-to-end to UML design components and QA test cases.

### 1.2 Product Scope & System Surfaces
QuickFix replaces a manual Nagpur call-centre workflow—where household requests for plumbers, electricians, and carpenters are logged in spreadsheets, technicians are dispatched via ad-hoc phone calls, and customers receive zero arrival visibility—with a unified three-surface digital marketplace:

1. **Customer Mobile Application (Android & iOS):** Self-service OTP onboarding, trade/service browsing with transparent upfront price estimation, real-time slot selection, automated technician matching, live GPS arrival ETA tracking, digital UPI/card/cash-verified settlement, GST invoice download, and 1–5 star ratings.
2. **Technician Field Application (Android-First, Bilingual Marathi/Hindi/English):** Shift availability toggle, one-tap job acceptance, turn-by-turn customer address navigation, 4-digit customer OTP job-start verification, digital extra-parts billing entry, offline transition buffering, and payout ledger tracking.
3. **Web Admin & Call-Centre Operations Panel:** Hybrid continuity desk allowing Nagpur call-centre staff to log phone bookings and override technician assignments, alongside owner controls for service catalog rate cards, KYC approval, financial reconciliation, dispute handling, and legacy spreadsheet data migration.

### 1.3 User Classes & Characteristics
| Actor ID | User Class | Primary Interface | Operational Characteristics & Needs |
|---|---|---|---|
| **ACT-01** | **Customer (Household End-User)** | Customer Mobile App | Urban/semi-urban Nagpur residents; expects UPI payments, Hindi/English labels, upfront pricing, and live arrival ETA. |
| **ACT-02** | **Field Technician (Plumber / Electrician / Carpenter)** | Technician Mobile App | Skilled tradespeople with varying smartphone literacy; operates in basements/dense areas with spotty cellular signal; prefers voice/Marathi/Hindi cues and ≤ 3-tap workflows. |
| **ACT-03** | **Call-Centre Agent** | Admin / Operations Web Panel | Existing office staff handling elderly/non-app callers; needs rapid 60-second phone booking entry and manual technician override (`FR-09`). |
| **ACT-04** | **Admin / Business Owner** | Admin / Operations Web Panel | Non-technical owner needing auditable financial reconciliation, rate-card governance, technician onboarding, and dispute resolution. |
| **ACT-05** | **Payment Gateway (PSP)** | External REST + Webhook API | PCI-DSS Level 1 external actor processing UPI Intent, cards, refunds, and signed settlement webhooks. |

### 1.4 Operational & Deployment Constraints
* **Legacy Spreadsheet Migration:** Historical customer contacts, service logs, and active technician rosters currently reside in unnormalized Excel/CSV spreadsheets with duplicate phone numbers and inconsistent Nagpur locality spellings; migration must preserve historical continuity without corrupting new bookings.
* **Nagpur Field Conditions:** Service coverage spans Nagpur Municipal Corporation (NMC) PIN codes `440001–440037` (e.g., Dharampeth, Sitabuldi, Civil Lines, Manish Nagar, Sadar, Hingna). Field technicians use budget Android smartphones (`2–4 GB RAM`) under intermittent 3G/4G signal.
* **Hybrid Call-Centre Continuity:** Existing phone booking channels cannot be shut down abruptly at Go-Live; phone calls must feed into the same unified `TimeSlot` and `Booking` database to prevent double-booking.
* **Contractual Envelope:** Total scope must fit strictly within **₹18,00,000** and **20 weeks**; non-essential features are strictly bounded via MoSCoW Won't-Have rules.

---

## 2. Requirements Elicitation Plan & Field Findings

### 2.1 Structured Elicitation Methodology
To prevent agency-driven scope assumptions, requirements elicitation was conducted over Weeks 1–2 using two complementary techniques:
1. **Semi-Structured Stakeholder Interviews:**
   * **Customers (`n = 12`):** Recent Nagpur call-centre callers across plumbing, electrical, and carpentry jobs.
   * **Technicians (`n = 10`):** 4 plumbers, 3 electricians, and 3 carpenters working in field zones.
   * **Call-Centre Staff (`n = 3`) & Business Owner (`n = 1`):** Dispatchers and proprietor managing daily operations and cash reconciliation.
2. **Legacy Artifact & Document Analysis:** Inspection of 6 months of call-log Excel spreadsheets (`~4,200` rows), paper carbon-copy job invoices, handwritten technician rate cards, and WhatsApp dispatch group transcripts.

### 2.2 Elicitation Findings & Justification Trace
| Stakeholder Source | Observed Legacy Pain Point / Artifact Finding | Root Cause | Resulting Requirement(s) |
|---|---|---|---|
| **Customers (`n = 12`)** | Never know when the technician will arrive; forced to make repeated follow-up calls. | Verbal phone dispatch lacks live telemetry or ETA notifications. | `FR-05` (Live Tracking & ETA), `NFR-02` |
| **Customers (`n = 12`)** | Frequent end-of-job arguments over inspection fee vs. actual repair charges. | Verbal quotes vary across call-centre operators and technicians. | `FR-02` (Dynamic Price Estimator), `FR-07` |
| **Technicians (`n = 10`)** | Fear complex English apps will slow them down on ladders/sites; poor signal in basements. | Unoptimized UI and lack of local state caching. | `FR-10`, `NFR-05` (Bilingual, ≤ 3 taps, Offline Queue) |
| **Call-Centre Staff (`n = 3`)** | Double-booked technicians when two agents edit the spreadsheet simultaneously; elderly callers still phone in. | Shared non-atomic Excel sheet without slot locking. | `FR-03` (300s Soft Lock), `FR-09` (Manual Override), `NFR-06` |
| **Business Owner (`n = 1`)** | Cash leakage, delayed daily tallying of technician payouts vs. platform commission, zero visibility into vendor progress. | Manual paper vouchers and unverified cash collection. | `FR-07` (Split Settlement), `FR-11` (Reconciliation Ledger), `NFR-03` |

> **Proper Justification (Why Elicitation Precedes Agency Coding):** Without formal interviews and spreadsheet analysis, an outsourced vendor typically builds a generic Urban-Company clone that ignores Nagpur's legacy phone-booking channel and low-connectivity technician realities—directly triggering Risk `R-01` (Technicians refuse to use app). Grounding the SRS in empirical field artifacts guarantees operational fit before paying Milestone 1.

---

## 3. Functional Requirements (`FR-01` to `FR-11`)

Every functional requirement below maps to explicit User Stories (`US-01` to `US-40`), Use Cases (`UC-01` to `UC-11`), and QA verification tests.

### `FR-01`: User Registration & OTP Verification (`US-01`, `US-02`, `US-03`)
* **Description:** Customers and technicians shall register and authenticate using a 10-digit Indian mobile number (`+91`) verified via a 6-digit SMS OTP valid for 180 seconds, with role-based JWT issuance (`CUSTOMER`, `TECHNICIAN`, `CALL_CENTRE`, `ADMIN`).
* **Inputs:** Mobile number, full name, Nagpur PIN code / service address (customer) or trade/KYC ID (technician), OTP code.
* **Outputs:** Verified user profile, short-lived JWT access token (`≤ 15 min`) + refresh token.
* **Acceptance Criteria:** Invalid OTPs lock verification after 5 consecutive failures for 15 minutes; duplicate mobile numbers within the same role are blocked.
* **Proper Justification:** Passwordless mobile OTP eliminates onboarding friction for Nagpur households and field workers while establishing verified phone identity for dispatch SMS/OTP handshakes.

### `FR-02`: Service Catalog & Transparent Dynamic Pricing Engine (`US-04`, `US-05`, `US-06`, `US-07`)
* **Description:** The platform shall organize services under three primary trades (`PLUMBING`, `ELECTRICAL`, `CARPENTRY`) with itemized base visit fees, complexity tiers, peak-slot surcharges (if configured by Admin), and enforceable price bounds (`₹199` minimum visit charge to `₹25,000` single-ticket cap).
* **Inputs:** `categoryId`, complexity tier, `slotId` (peak vs. standard).
* **Outputs:** Itemized pre-booking price estimate (`baseVisitFee + estimatedLabor + GST 18%`).
* **Acceptance Criteria:** Prices outside `[₹199, ₹25,000]` are rejected from instant self-checkout and routed to Admin custom quote; customers explicitly view estimated price prior to slot confirmation.
* **Proper Justification:** Upfront rate-card standardization directly mitigates **Risk R-03 (Pricing Disputes, Exposure 1.5)** observed in legacy paper-slip operations.

### `FR-03`: Real-Time Slot Selection & Temporary Slot Locking (`US-08`, `US-09`, `US-10`, `US-11`)
* **Description:** Customers and Call-Centre Agents shall view real-time available service slots within Nagpur operating hours (`08:00–20:00 IST`) filtered by trade and Nagpur zone (`nagpurZoneCode`). Upon selection, `TimeSlot` acquires an atomic 300-second soft lock (`SOFT_LOCKED`) before transitioning to `BOOKED`.
* **Inputs:** `serviceDate`, `startTime` (`08:00`–`20:00`), `nagpurZoneCode`, `tradeName`.
* **Outputs:** Available slot list; Redis + DB optimistic lock token (`TTL = 300s`).
* **Acceptance Criteria:** Expired soft locks release capacity automatically at `t = 300s`; two concurrent requests for the final technician capacity in a slot never result in two confirmed bookings.
* **Proper Justification:** Eliminates the legacy spreadsheet race condition where two call-centre staff accidentally promised the same plumber to two households at the same hour.

### `FR-04`: Automated Skill-Based & Zone-Based Technician Assignment (`US-12`, `US-13`, `US-14`, `US-15`)
* **Description:** Upon pending booking creation, `AssignmentEngine` shall query technicians matching exact `primarySkill == tradeName`, active `assignedZones` containing the customer's `nagpurZoneCode`, `availabilityStatus == ONLINE`, and zero conflicting `TimeSlot` bookings, ranking eligible candidates by proximity, acceptance rate, and `avgRating`.
* **Inputs:** `bookingId`, `slotId`, `tradeName`, `nagpurZoneCode`.
* **Outputs:** Push notification dispatch to top-ranked technician (`60s` response window; up to 3 cascade attempts before queuing Call-Centre manual fallback).
* **Acceptance Criteria:** A plumber is never auto-assigned to an electrical or carpentry job; cascade reassignment triggers automatically if a technician declines or times out within 60 seconds.
* **Proper Justification:** Replaces subjective phone dispatch with deterministic skill/zone matching, cutting dispatch turnaround from ~25 minutes to under 2 minutes.

### `FR-05`: Live Technician Arrival Tracking & ETA Telemetry (`US-16`, `US-17`, `US-18`)
* **Description:** Once a booking enters `TechnicianEnRoute`, the Technician App shall stream GPS coordinates (`currentLatLng`) every 15 seconds (with battery-aware throttling) so the Customer App and Admin Panel display live map position and recalculated arrival ETA.
* **Inputs:** Technician GPS coordinates (`lat`, `lng`), booking ID.
* **Outputs:** Live ETA countdown (minutes) and map marker update on Customer App + SMS fallback link if customer is offline.
* **Acceptance Criteria:** Telemetry updates render within 5 seconds of receipt; location streaming stops automatically once job enters `InProgress` to protect technician battery and privacy.
* **Proper Justification:** Directly addresses the owner's core complaint that "customers cannot see when someone will arrive," eliminating inbound anxiety calls to the Nagpur call centre.

### `FR-06`: Job Lifecycle Status Updates & OTP Start/Completion Handshake (`US-19`, `US-20`, `US-21`, `US-22`)
* **Description:** Every booking shall follow a strict finite state machine (`Requested` → `SlotLocked` → `Assigned` → `TechnicianEnRoute` → `InProgress` → `Completed` → `PaidAndClosed`, with `Reassigned` and `Cancelled` branches). Moving from `TechnicianEnRoute` to `InProgress` requires entering the customer's 4-digit Start OTP (`startOtpHash`).
* **Inputs:** State transition trigger, 4-digit Start OTP, optional spare-parts addition fee (capped within ₹25,000 limit and requiring customer in-app approval).
* **Outputs:** Immutable audit entry (`actorId`, `oldState`, `newState`, `timestamp_IST`) and customer push/SMS alert.
* **Acceptance Criteria:** Technicians cannot mark a job `InProgress` or `Completed` without customer OTP verification or Admin emergency bypass log.
* **Proper Justification:** OTP handshake prevents fake job completions and ensures timestamped billing integrity for hourly/tiered labor calculations.

### `FR-07`: Digital Payments, Split-Settlement & GST Invoicing (`US-23`, `US-24`, `US-25`, `US-26`)
* **Description:** Upon job completion, the Customer App shall present an itemized bill (`baseFee + extraApprovedParts + GST`) payable via UPI, Debit/Credit Card, or Admin-verified Cash Collected (`CASH_COLLECTED`). Digital payments integrate with `PaymentGateway` (`ACT-05`), verify HMAC-SHA256 webhooks, compute platform commission vs. `technicianPayout`, and issue a downloadable PDF GST invoice.
* **Inputs:** `bookingId`, `finalAmount`, `paymentMode`, gateway webhook payload & signature.
* **Outputs:** `Payment` ledger record (`CAPTURED`/`RECONCILED`), split calculation, GST invoice PDF.
* **Acceptance Criteria:** Invalid webhook signatures are rejected (`HTTP 401`); cash collections automatically debit technician float balance in Admin ledger.
* **Proper Justification:** Automates commission accounting and prevents revenue leakage between cash-on-delivery households and digital UPI transactions.

### `FR-08`: Customer Ratings, Reviews & Service Quality Feedback (`US-27`, `US-28`, `US-29`)
* **Description:** After a booking reaches `PaidAndClosed`, the Customer App shall unlock a one-time 1–5 integer star rating and optional text review (`≤ 500` chars). Submission triggers recalculation of `Technician.avgRating` used in `AssignmentEngine` ranking.
* **Inputs:** `bookingId`, `starScore` (`1..5`), `reviewText`.
* **Outputs:** Persisted `Rating` record, updated `avgRating`.
* **Acceptance Criteria:** Ratings cannot be submitted before `PaidAndClosed` or modified more than once; scores `< 1` or `> 5` are rejected.
* **Proper Justification:** Creates transparent quality accountability that incentivizes punctuality and clean workmanship across Nagpur neighborhoods.

### `FR-09`: Call-Centre Manual Booking Creation & Technician Override (`US-30`, `US-31`, `US-32`, `US-33`)
* **Description:** Call-Centre Agents (`ACT-03`) shall create bookings on behalf of telephone callers using the same `TimeSlot` inventory (`bookingSource = CALL_CENTRE`) and manually override technician assignments (assigning a preferred, adjacent-zone, or buffer technician when auto-match fails or VIP callers request a known tradesperson).
* **Inputs:** Caller phone, address, service category, slot, optional override `technicianId` + mandatory override reason code.
* **Outputs:** Confirmed `Booking` with SMS confirmation + Start OTP sent to caller's mobile (even without app installed).
* **Acceptance Criteria:** Override actions are logged with `agentId` and reason; cannot override onto a technician who already holds a confirmed overlapping booking.
* **Proper Justification:** Preserves 100% of QuickFix's existing telephone customer revenue during digital transition while giving customers the benefit of SMS OTP and slot guarantees.

### `FR-10`: Technician Onboarding, Skill Verification & Availability Toggle (`US-34`, `US-35`, `US-36`)
* **Description:** Admin shall onboard technicians with verified trade skill (`PLUMBING`, `ELECTRICAL`, `CARPENTRY`), Aadhaar/PAN KYC status, bank account for payouts, and assigned Nagpur zones. Technicians shall toggle their live duty state (`ONLINE`, `BUSY`, `OFFLINE`) via a single large home-screen switch.
* **Inputs:** Technician KYC packet, trade certification, zone list, availability toggle command.
* **Outputs:** Active technician directory entry; real-time eligibility update in `AssignmentEngine`.
* **Acceptance Criteria:** Technicians with unverified KYC (`kycVerified = false`) cannot toggle `ONLINE`; toggling `OFFLINE` prevents new assignments without cancelling already accepted jobs.
* **Proper Justification:** Prevents unqualified dispatch and makes shift control effortless for field workers (`R-01` usability mitigation).

### `FR-11`: Admin Reconciliation Dashboard, Dispute Log & Spreadsheet Migration (`US-37`, `US-38`, `US-39`, `US-40`)
* **Description:** Admin Panel shall provide daily/weekly financial reconciliation contrasting gateway settlements, cash collections, platform commissions, and technician payouts; a dispute resolution workflow (refund/price adjustment); and a validated CSV/Excel importer for legacy Nagpur call-centre spreadsheets.
* **Inputs:** Date range, PSP settlement CSV/webhook feed, legacy Excel upload, dispute ID & resolution note.
* **Outputs:** Matched/mismatched reconciliation report (`CSV/PDF`), payout batch approval, migration validation error summary.
* **Acceptance Criteria:** Any discrepancy `> ₹0.01` between booking invoice and PSP capture is flagged as `UNRECONCILED_ALERT` within 5 minutes; spreadsheet import validates phone format and deduplicates prior to commit.
* **Proper Justification:** Gives the first-time software owner complete financial audit control (directly mitigating **Risk R-04: Payment Reconciliation Errors**) and ensures clean legacy cutover.

---

## 4. Measurable Non-Functional Requirements (`NFR-01` to `NFR-06`)

> **Governance Rule:** Vague qualitative assertions (e.g., *"the system shall be fast"*, *"the app shall be secure"*) are strictly prohibited from this SRS and fail Milestone 1 acceptance. Every NFR carries a quantitative target and test method.

| NFR ID | Category | Quantitative Measurable Target | Verification Method | Proper Justification |
|---|---|---|---|---|
| **NFR-01** | **Availability & Uptime** | **≥ 99.5%** service availability during Nagpur operating hours (`07:00–22:00 IST`, ≤ `27 min` unplanned downtime/month); scheduled maintenance strictly `01:00–04:00 IST`; failover **RTO ≤ 15 min**, **RPO ≤ 5 min**. | Synthetic health checks every 60s + cloud uptime logs during Beta/UAT. | Morning/evening plumbing & electrical emergencies drop revenue immediately if dispatch APIs go dark during business hours. |
| **NFR-02** | **Response Time & Concurrency** | Under **500 concurrent users** & **50 bookings/min**: `p95 ≤ 1.5s` for slot/price lookup; `p95 ≤ 2.5s` for booking creation + auto-assignment; `p95 ≤ 2.0s` for Admin ledger queries; Android cold app launch **≤ 3.0s** on 4 GB RAM device. | k6 / JMeter load test suite executed prior to M3 Beta & M4 UAT. | Prevents user abandonment during evening peak booking spikes and ensures call-centre agents never stall with callers on hold. |
| **NFR-03** | **Payment Security & Privacy** | **0** raw card numbers/CVV/UPI PINs stored on QuickFix servers (100% PCI-DSS Level 1 PSP tokenization); **TLS 1.3** enforced on all APIs; **AES-256** encryption at rest for Aadhaar/PAN/bank fields; JWT access TTL **≤ 15 min**; **100%** invalid HMAC-SHA256 PSP webhooks rejected (`HTTP 401`). | OWASP ZAP scan, webhook spoofing penetration tests, DB column encryption audit. | Protects household payment trust and prevents legal/GST/RBI compliance liability for the owner. |
| **NFR-04** | **Scalability & Growth** | Stateless API + DB tier scales horizontally to **2,500 bookings/day**, **10,000 households**, and **500 active technicians** (5× Nagpur Year-1 baseline) with **< 10%** degradation in `p95` latency and zero schema rework. | Load ramp test (`1×` → `5×` synthetic data volume) at M3 Beta gate. | Protects owner's ₹18L investment from premature rewrites as Nagpur customer adoption grows. |
| **NFR-05** | **Field Usability & Offline Resilience** | Technician core flow (`Accept` → `EnRoute` → `Start OTP` → `Complete`) completed in **≤ 3 taps** per state; Marathi/Hindi/English toggle; WCAG AA contrast **≥ 4.5:1**; local SQLite queue buffers up to **20 state transitions** when RSSI `< -110 dBm`, auto-syncing within **10s** of signal recovery with 0 duplicates. | Field usability test with 5 Nagpur technicians + network-throttled (`0 kbps` toggle) mobile test. | Directly mitigates **Risk R-01 (Technicians refuse app)** caused by English-only friction or basement signal drops. |
| **NFR-06** | **Data Integrity & Auditability** | **0%** double-bookings of the same technician/slot across **100 concurrent parallel requests**; **100%** immutable state/financial audit logs retained **≥ 7 years**; legacy spreadsheet import achieves **≥ 99.9%** record accuracy (`≤ 1` error per 1,000 valid rows). | Concurrency race test (100 threads targeting 1 slot) + migration dry-run reconciliation script. | Eliminates legacy Excel double-booking chaos and satisfies statutory 7-year GST audit retention. |

---

## 5. MoSCoW Prioritization Table

| Priority | Requirement IDs | Scope Summary | Business & Contractual Justification |
|---|---|---|---|
| **Must-Have (M)** | `FR-01`, `FR-02`, `FR-03`, `FR-04`, `FR-06`, `FR-07`, `FR-09`, `FR-10`, `NFR-01`, `NFR-02`, `NFR-03`, `NFR-06` | OTP auth, catalog & bounded dynamic pricing, atomic slot locking, skill/zone auto-assignment, OTP job handshake, digital/cash payment & GST invoice, call-centre override, tech onboarding, uptime, latency, PCI security, and data integrity. | Non-negotiable MVP core. Without these 8 FRs and 4 NFRs, QuickFix cannot legally accept payments, prevent double-bookings, or preserve call-centre revenue at Week-14 Beta or Week-20 Go-Live. |
| **Should-Have (S)** | `FR-05`, `FR-11`, `NFR-04`, `NFR-05` | Live GPS arrival tracking & ETA, Admin reconciliation dashboard & migration tool, 5× scalability, and offline/bilingual field usability. | High-impact operational commitments explicitly cited in problem brief (arrival visibility, financial control, Nagpur field adoption). Full implementation scheduled in Sprints 3–4; offline queue & live map hardened prior to UAT. |
| **Could-Have (C)** | `FR-08` (Rich text reviews & technician leaderboard; basic 1–5 star rating retained in Sprint 4) | Public customer text reviews, photo uploads, and technician performance badges. | Valuable retention lever, but if Week-10 schedule slippage (`-15%` variance) threatens Week-14 Beta (`Risk R-02`), rich review moderation/leaderboards can safely shift to a Week-19 fast-follow without jeopardizing core dispatch or payments. |
| **Won't-Have in Release 1.0 (W)** | `W-01` Spare-parts e-commerce catalog; `W-02` Annual AMC/VIP subscriptions; `W-03` Multi-city expansion outside Nagpur; `W-04` AI chatbot / video diagnostics | Deferred post-Go-Live Phase 2 backlog items. | Explicitly excluded to prevent scope creep, protect the **₹18,00,000 fixed budget**, and enforce delivery within **20 weeks**. |

---

## 6. Complete Requirements Traceability Matrix (RTM)

Every single FR (`FR-01` to `FR-11`) and NFR (`NFR-01` to `NFR-06`) is traced forward to its User Stories (`US-01`–`US-40`), Use Case (`UC-01`–`UC-11`), Domain Class/Method, and Test Case ID:

| Req ID | Story IDs (`40 Total`) | Use Case | Design Module & Class/Method | Verification Test Case ID(s) | Priority |
|---|---|---|---|---|---|
| **FR-01** | `US-01`, `US-02`, `US-03` | `UC-01` | Auth Module (`Customer.register`, `Customer.verifyOTP`) | `TC-FR01-01`, `TC-ECP-01` | Must |
| **FR-02** | `US-04`, `US-05`, `US-06`, `US-07` | `UC-02` | Catalog & Pricing (`ServiceCategory.calculateEstimate`) | `TC-BVA-PR01..07`, `TC-ECP-02..05` | Must |
| **FR-03** | `US-08`, `US-09`, `US-10`, `US-11` | `UC-03` | Booking Mgmt (`TimeSlot.checkAvailability`, `acquireSoftLock`) | `TC-BVA-SL01..07`, `TC-DT-01..09` | Must |
| **FR-04** | `US-12`, `US-13`, `US-14`, `US-15` | `UC-04` | Assignment Engine (`AssignmentEngine.assignTechnician`, `rankCandidates`) | `TC-DT-01..09`, `TC-FR04-01` | Must |
| **FR-05** | `US-16`, `US-17`, `US-18` | `UC-05` | Telemetry (`Technician.updateLiveLocation`, `Booking`) | `TC-FR05-01`, `TC-FR05-02` | Should |
| **FR-06** | `US-19`, `US-20`, `US-21`, `US-22` | `UC-06` | Booking Lifecycle (`Booking.updateState`, `Technician.verifyStartOTP`) | `TC-FR06-01`, `TC-ST-01` | Must |
| **FR-07** | `US-23`, `US-24`, `US-25`, `US-26` | `UC-07` | Billing & PSP (`Payment.initiateCheckout`, `verifyGatewayWebhook`) | `TC-FR07-01`, `TC-FR07-02` | Must |
| **FR-08** | `US-27`, `US-28`, `US-29` | `UC-08` | Reputation (`Rating.validateEligibility`, `recalculateTechnicianAverage`) | `TC-ECP-09..12`, `TC-FR08-01` | Could |
| **FR-09** | `US-30`, `US-31`, `US-32`, `US-33` | `UC-09` | Call-Centre Override (`AssignmentEngine.manualOverrideAssign`) | `TC-DT-02`, `TC-DT-04`, `TC-DT-06`, `TC-DT-08` | Must |
| **FR-10** | `US-34`, `US-35`, `US-36` | `UC-10` | Workforce (`Technician.toggleAvailability`, KYC Admin) | `TC-FR10-01`, `TC-FR10-02` | Must |
| **FR-11** | `US-37`, `US-38`, `US-39`, `US-40` | `UC-11` | Admin Ledger & Migration (`Payment.markReconciled`, Importer) | `TC-FR11-01`, `TC-FR11-02` | Should |
| **NFR-01** | Cross-Cutting (`US-01..40`) | `UC-01..11` | Cloud Infra & Failover Monitor | `TC-NFR01-UPTIME` | Must |
| **NFR-02** | Cross-Cutting (`US-08..15`) | `UC-02..04` | Redis Cache, Stateless API & Indexing | `TC-NFR02-LOAD500` | Must |
| **NFR-03** | Cross-Cutting (`US-23..26`) | `UC-01`, `UC-07` | TLS 1.3 Gateway, AES-256 Vault, HMAC Middleware | `TC-NFR03-SEC` | Must |
| **NFR-04** | Cross-Cutting | `UC-03..04` | Horizontal Pod Autoscale & Read Replicas | `TC-NFR04-SCALE5X` | Should |
| **NFR-05** | `US-19..22`, `US-34..36` | `UC-06`, `UC-10` | Technician App Local SQLite Sync Queue & i18n | `TC-NFR05-OFFLINE` | Should |
| **NFR-06** | `US-08..11`, `US-37..40` | `UC-03`, `UC-11` | `ISlotReservationPort` Lock + Audit Log Append Store | `TC-NFR06-RACE100` | Must |
