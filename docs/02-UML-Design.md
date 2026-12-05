# Deliverable 2: Software Design & UML Package (Internally Consistent)

**Project:** QuickFix — Home Services Booking Marketplace (Case Study No. 62)  
**Milestone Alignment:** Milestone 2 — Design Sign-off (Week 6 | 15% = ₹2,70,000)  
**Prepared By:** Prince Singh (Roll No. `150096725168`)  

---

## 1. UML Consistency Contract

To protect the business owner from receiving disconnected "shelfware" diagrams from the outsourced agency, all five UML artifacts below share **one strict domain vocabulary**:
* **Actors:** `Customer (ACT-01)`, `Technician (ACT-02)`, `Call-Centre Agent (ACT-03)`, `Admin / Ops (ACT-04)`, and `Payment Gateway (ACT-05)`.
* **Domain Classes:** `Customer`, `ServiceCategory`, `TimeSlot`, `Booking`, `Technician`, `AssignmentEngine`, `Payment`, `Rating`, and boundary interface `ISlotReservationPort`.
* **Cross-Diagram Method Lock:** Every method invoked in the Sequence Diagram (`calculateEstimate`, `checkAvailability`, `acquireSoftLock`, `createPendingBooking`, `assignTechnician`, `findEligibleTechnicians`, `rankCandidates`, `acceptAssignment`, `confirmBookingLock`, `attachTechnician`, `releaseLock`, `updateState`) exists verbatim with identical parameters in the Class Diagram and State Machine Diagram.

---

## 2. Diagram 1 — UML Use Case Diagram

![UML Use Case Diagram](../diagrams/01_use_case_diagram.png)

### Use Case & Actor Traceability Summary
* **Self-Service Booking Chain:** `Customer` initiates `UC-01` (Register/OTP), `UC-02` (Browse & Price), and `UC-03` (Select & Lock Slot). `UC-03` strictly `<<include>>`s `UC-02` (upfront price validation) and `UC-04` (Automated Skill/Zone Technician Assignment).
* **Call-Centre Fallback Extension:** When `AssignmentEngine` finds no available technician within the 60-second cascade window, `UC-09` (Call-Centre Manual Override) `<<extend>>`s `UC-04` so `Call-Centre Agent` can assign a buffer or preferred tradesperson without losing the booking.
* **Settlement & Reconciliation Chain:** `UC-06` (Update Job Status & Start OTP) `<<include>>`s `UC-07` (Pay & Generate GST Invoice) upon completion, which interacts with external `Payment Gateway (ACT-05)` and `<<include>>`s `UC-11` (Reconcile Payouts & Manage Disputes) for `Admin (ACT-04)`.

---

## 3. Diagram 2 — UML Class Diagram

![UML Class Diagram](../diagrams/02_class_diagram.png)

### Domain Class & Multiplicity Specification
| Class / Interface | Key Attributes | Core Method Signatures | Multiplicities & Role |
|---|---|---|---|
| **`Customer`** | `customerId`, `fullName`, `phoneNumber`, `defaultAddress`, `nagpurZoneCode`, `isPhoneVerified` | `register()`, `verifyOTP()`, `requestBooking()`, `submitRating()` | `1` Customer places `0..*` `Booking`s |
| **`ServiceCategory`** | `categoryId`, `tradeName {PLUMB, ELEC, CARP}`, `baseVisitFee`, `hourlyRate`, `minPrice`, `maxPrice`, `estimatedDurationMins` | `calculateEstimate(tier, isPeak)`, `getActiveServices()` | `1` Category classifies `0..*` `Booking`s |
| **`TimeSlot`** | `slotId`, `serviceDate`, `startTime`, `endTime`, `nagpurZoneCode`, `availableCapacity`, `lockStatus`, `lockExpiresAt` | `checkAvailability()`, `acquireSoftLock()`, `confirmBookingLock()`, `releaseLock()` | `1` Slot holds `0..*` `Booking`s; realizes `ISlotReservationPort` |
| **`Booking`** | `bookingId`, `bookingRef`, `customerId`, `categoryId`, `slotId`, `technicianId`, `bookingSource`, `status`, `estimatedAmount`, `finalAmount`, `startOtpHash` | `createPendingBooking()`, `attachTechnician()`, `updateState()`, `cancelBooking()`, `finalizeInvoice()` | Aggregate root coordinating Customer, Slot, Technician, Payment (`1:0..1`), Rating (`1:0..1`) |
| **`Technician`** | `technicianId`, `fullName`, `phoneNumber`, `primarySkill`, `assignedZones`, `availabilityStatus`, `avgRating`, `currentLatLng` | `toggleAvailability()`, `acceptAssignment()`, `updateLiveLocation()`, `verifyStartOTP()`, `markJobCompleted()` | `0..1` Technician assigned to `0..*` `Booking`s; receives `0..*` `Rating`s |
| **`AssignmentEngine`** | `maxSearchRadiusKm`, `responseTimeoutSec`, `fallbackToCallCentre` | `findEligibleTechnicians()`, `rankCandidates()`, `assignTechnician()`, `manualOverrideAssign()` | Stateless domain coordinator querying `Technician` and calling `ISlotReservationPort` |
| **`Payment`** | `paymentId`, `bookingId`, `gatewayTxnRef`, `amount`, `platformCommission`, `technicianPayout`, `paymentMode`, `settlementStatus` | `initiateCheckout()`, `verifyGatewayWebhook()`, `computeSplitPayout()`, `markReconciled()` | Composition (`1:0..1`) owned by `Booking` |
| **`Rating`** | `ratingId`, `bookingId`, `customerId`, `technicianId`, `starScore`, `reviewText`, `createdAt` | `validateEligibility()`, `persistFeedback()`, `recalculateTechnicianAverage()` | Immutable post-settlement feedback entity (`1:0..1` per `Booking`) |

---

## 4. Diagram 3 — UML Sequence Diagram ("Book a Service Slot and Assign a Technician")

![UML Sequence Diagram](../diagrams/03_sequence_diagram.png)

### Step-by-Step Execution Flow
1. **Price & Capacity Pre-Check (Msgs 1–3.1):** `Customer` requests a booking via `app:CustomerAppUI`. The UI queries `cat:ServiceCategory.calculateEstimate(tier, isPeakSlot)` for transparent pricing (`FR-02`) and validates capacity via `slot:TimeSlot.checkAvailability(nagpurZoneCode, tradeName)`.
2. **Atomic Soft Lock (Msgs 4–5):** `app` calls `slot.acquireSoftLock(customerId, ttlSec=300)` to reserve slot capacity in Redis/DB (`NFR-06`) and instantiates `bkg:Booking.createPendingBooking(...)` in `SlotLocked` state.
3. **Decoupled Asynchronous Assignment (Msgs 6–8):** `bkg` invokes `eng:AssignmentEngine.assignTechnician(bookingId, slotId)` asynchronously. `AssignmentEngine` filters eligible tradespeople via `findEligibleTechnicians(skill, zone, slotId)` and prioritizes candidates via `rankCandidates(candidates)`.
4. **Alternative Fragment (`alt`):**
   * **Happy Path (`[eligible technician accepts within 60s]`):** `eng` calls `tech.acceptAssignment(bookingId)` → `slot.confirmBookingLock()` (`SOFT_LOCKED → BOOKED`) → `bkg.attachTechnician(technicianId)` → UI displays technician name & ETA (`Msgs 9a–9e`).
   * **Fallback Path (`[else: no technician available OR acceptance timeout]`):** `eng` calls `slot.releaseLock()`, updates booking state via `bkg.updateState(PENDING_MANUAL_DISPATCH, sys)`, and pushes the job onto the Nagpur Call-Centre override queue (`Msgs 10a–10d`).

---

## 5. Diagram 4 — UML Activity Diagram (End-to-End Workflow)

![UML Activity Diagram](../diagrams/04_activity_diagram.png)

### Key Workflow & Concurrency Highlights
* **Four Swimlanes:** Clean separation of responsibilities across **Customer / Call-Centre Agent**, **QuickFix Platform**, **Technician**, and **Payment Gateway & Admin**.
* **Fallback Loops:** Unavailability loops cleanly back to alternate slot selection; failed auto-matching routes immediately into Call-Centre Manual Override (`FR-09`) before merging into the execution fork.
* **Parallel Fork/Join:** Once a technician is assigned, technician field transit (`TechnicianEnRoute`) and live GPS ETA telemetry streaming to the customer run concurrently between the UML Fork and Join bars, converging at the mandatory **4-digit Start OTP verification** step (`FR-06`).
* **Payment Retry Loop:** Gateway failure routes back into retry/cash fallback until verified capture transitions the booking to `PaidAndClosed` and unlocks rating submission.

---

## 6. Diagram 5 — UML State Machine Diagram (`ServiceBooking` Lifecycle)

![UML State Machine Diagram](../diagrams/05_state_machine_diagram.png)

### State Transition Audit Matrix
| Current State | Trigger Event & Guard | Action Executed | Next State |
|---|---|---|---|
| `● Initial` | Customer opens booking request | `validateCatalog()` | `Requested` |
| `Requested` | `[slotAvailable]` | `acquireSoftLock(300s)` / `createPendingBooking()` | `SlotLocked` |
| `SlotLocked` | `lockTimeout(300s)` OR `customerAborts` | `releaseLock()` | `Cancelled` → `◉` |
| `SlotLocked` | `[techAccepts]` | `confirmBookingLock()` / `attachTechnician()` | `Assigned` |
| `Assigned` | `techDeclines` OR `noShow(>10m)` | `releaseOldTech()` | `Reassigned` |
| `Reassigned` | `newTechAccepts` | `attachTechnician()` | `Assigned` |
| `Reassigned` | `[noTechFound]` | `releaseLock()` / `refundFull()` | `Cancelled` → `◉` |
| `Assigned` | `customerCancels [>=2h prior]` | `releaseLock()` / `refundFull()` | `Cancelled` → `◉` |
| `Assigned` | `startJourney()` | `pushETA()` / start GPS stream | `TechnicianEnRoute` |
| `TechnicianEnRoute` | `verifyStartOTP() [otpValid]` | Log work start timestamp & stop GPS | `InProgress` |
| `InProgress` | `markJobCompleted()` | `finalizeInvoice()` | `Completed` |
| `Completed` | `webhookVerified [paid]` | `issueGSTInvoice()` & unlock `Rating` | `PaidAndClosed` → `◉` |

---

## 7. Architectural Justification: High Cohesion & Loose Coupling

> **Proper Justification — Why Booking Management and Technician Assignment Must Be Loosely Coupled & Highly Cohesive:**

### 7.1 How Loose Coupling Is Achieved
1. **Interface Segregation via `ISlotReservationPort`:** As shown in the Class Diagram, `AssignmentEngine` never directly mutates `TimeSlot` database rows or reads `Booking` internal state tables. Instead, `AssignmentEngine` interacts exclusively through the abstract interface `ISlotReservationPort` (`requestLock`, `confirmSlot`, `releaseSlot`). If the database locking backend changes (e.g., from PostgreSQL advisory locks to Redis Redlock), `AssignmentEngine` requires **zero code changes**.
2. **Asynchronous Event-Driven Handshake:** When `Booking.createPendingBooking()` succeeds, it dispatches an asynchronous `assignTechnician(bookingId, slotId)` command (message 6 in the Sequence Diagram) rather than holding an open HTTP database transaction while waiting 60 seconds for a technician's phone push response. If no technician responds, `Booking` transitions cleanly via a documented contract (`updateState(PENDING_MANUAL_DISPATCH)`) without crashing checkout.
3. **Separate Data Ownership:** Booking Management owns slot inventory and customer scheduling state; Technician Assignment owns workforce availability, geo-zones, and ranking heuristics. Zero shared mutable globals or cross-module SQL joins exist across module boundaries.

### 7.2 How High Cohesion Is Enforced Inside Each Module
* **Booking Management Module (`Booking`, `TimeSlot`):** Single responsibility = **temporal capacity integrity and lifecycle state transitions**. It knows *nothing* about how technicians are scored (rating weights or distance radii).
* **Technician Assignment Module (`AssignmentEngine`, `Technician`):** Single responsibility = **spatial, skill, and availability matching**. It knows *nothing* about GST billing, UPI payment webhooks, or invoice PDF generation.
* **Billing & Reputation Isolation (`Payment`, `Rating`):** Payment webhook validation and 7-year GST ledger logic live strictly inside `Payment`; rating eligibility and weighted star aggregation live strictly inside `Rating`.

### 7.3 Business & Agency Control Benefits for the QuickFix Owner
* **Parallel Vendor Development:** The agency's backend squad can evolve technician ranking algorithms (e.g., adding monsoon surge routing in Nagpur) independently without breaking checkout stability or re-testing payment webhooks.
* **Fault Isolation (Blast Radius Containment):** Even if the automated matching queue stalls during high load, Call-Centre Override (`FR-09`) continues assigning jobs through the exact same `ISlotReservationPort` interface with zero downtime for customers.
* **Objective Milestone 2 Gate:** Rejecting spaghetti cross-module coupling at Week 6 prevents the #1 cause of late integration defects at Week 14 Beta.
