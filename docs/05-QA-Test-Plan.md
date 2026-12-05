# Deliverable 5: Testing & Quality Assurance Plan + Evidence

**Project:** QuickFix — Home Services Booking Marketplace (Case Study No. 62)  
**Milestone Alignment:** Supports M3 Beta Gate (Week 14) & M4 UAT Sign-off (Week 18 | 25% = ₹4,50,000)  
**Prepared By:** Prince Singh (Roll No. `150096725168`)  

---

## 1. QA Strategy & Defect Prevention Philosophy

Because the owner has no internal engineering team, QA cannot rely on vendor "happy-path" testing. Test cases are derived systematically from the SRS (`FR-01..FR-11`, `NFR-01..NFR-06`) using black-box specification techniques (**Boundary Value Analysis**, **Equivalence Class Partitioning**, **Decision Tables**) specifically targeting QuickFix's highest business-risk logic: **slot availability locking**, **pricing boundaries**, and **technician skill/zone matching**.

---

## 2. Boundary Value Analysis (BVA)

### 2.1 BVA Test Suite 1 — Service Slot Start Time Field (`TimeSlot.startTime`)
* **Business Rule (`FR-03`):** Nagpur operating booking window spans **`08:00 IST` (minimum = 480 mins)** to **`20:00 IST` (maximum = 1200 mins)** at 1-minute validation precision. Standard 7-point BVA tests `min-1, min, min+1, nominal, max-1, max, max+1`:

| Test ID | BVA Point | Input `startTime` | Expected System Behavior | Priority |
|---|---|---|---|---|
| **TC-BVA-SL01** | `min - 1` (Invalid Lower) | `07:59` | **Reject** (`HTTP 400: ERR_SLOT_OUTSIDE_HOURS`; prompt earliest `08:00`) | High |
| **TC-BVA-SL02** | `min` (Lower Boundary) | `08:00` | **Accept**; query open morning technicians & acquire soft lock | High |
| **TC-BVA-SL03** | `min + 1` (Just Above Min) | `08:01` | **Accept** (or snap cleanly to earliest valid slot block if 30m UI picker) | Medium |
| **TC-BVA-SL04** | `nominal` (Mid-Day) | `14:00` | **Accept**; standard pricing applied, normal slot lock acquired | High |
| **TC-BVA-SL05** | `max - 1` (Just Below Max) | `19:59` | **Accept**; check evening technician shift availability | Medium |
| **TC-BVA-SL06** | `max` (Upper Boundary) | `20:00` | **Accept** as final booking entry (with evening surcharge if configured) | High |
| **TC-BVA-SL07** | `max + 1` (Invalid Upper) | `20:01` | **Reject** (`HTTP 400: ERR_SLOT_OUTSIDE_HOURS`; offer next day `08:00`) | High |

### 2.2 BVA Test Suite 2 — Service Price Field (`ServiceCategory` / `Booking.finalAmount`)
* **Business Rule (`FR-02`, `FR-07`):** Minimum platform inspection/visit price = **`₹199`**; maximum single instant-checkout job cap = **`₹25,000`** (above ₹25,000 requires Admin custom offline quote to mitigate `Risk R-03` & fraud).

| Test ID | BVA Point | Input Price (₹) | Expected System Behavior | Priority |
|---|---|---|---|---|
| **TC-BVA-PR01** | `min - 1` (Invalid Lower) | `₹198` | **Reject** (`ERR_PRICE_BELOW_MIN`: min visit fee is ₹199) | High |
| **TC-BVA-PR02** | `min` (Lower Boundary) | `₹199` | **Accept**; valid inspection-only invoice generated with GST | High |
| **TC-BVA-PR03** | `min + 1` (Just Above Min) | `₹200` | **Accept**; checkout session initiated | Medium |
| **TC-BVA-PR04** | `nominal` (Typical Repair) | `₹1,250` | **Accept**; commission split & UPI checkout succeed | High |
| **TC-BVA-PR05** | `max - 1` (Just Below Max) | `₹24,999` | **Accept**; high-value OTP + digital payment authorized | Medium |
| **TC-BVA-PR06** | `max` (Upper Boundary) | `₹25,000` | **Accept**; maximum instant-checkout boundary honored | High |
| **TC-BVA-PR07** | `max + 1` (Invalid Upper) | `₹25,001` | **Reject / Escalate** (`ERR_REQUIRES_ADMIN_QUOTE`: blocked from instant self-checkout) | High |

---

## 3. Equivalence Class Partitioning (ECP)

| Feature Domain | Partition ID | Equivalence Class Description | Representative Sample Input | Validity | Test ID |
|---|---|---|---|---|---|
| **Customer Auth (`FR-01`)** | `ECP-PH-V` | Valid 10-digit Indian mobile (`6/7/8/9` start) | `+91-9823012345` | **Valid** | `TC-ECP-01` |
| **Customer Auth (`FR-01`)** | `ECP-PH-I1` | `< 10` digits, non-numeric, or invalid prefix (`1..5`) | `98230123` / `1234567890` | **Invalid** | `TC-ECP-02` |
| **Nagpur Service Area** | `ECP-PIN-V` | Registered Nagpur NMC PIN (`440001`–`440037`) | `440010` (Dharampeth) | **Valid** | `TC-ECP-03` |
| **Nagpur Service Area** | `ECP-PIN-I` | Out-of-city PIN code outside Nagpur limits | `400001` (Mumbai) | **Invalid** | `TC-ECP-04` |
| **Pricing / Coupon (`FR-02`)** | `ECP-CP-V` | Active promo code meeting min ₹499 cart value | `NGP100` on `₹850` job | **Valid** | `TC-ECP-05` |
| **Pricing / Coupon (`FR-02`)** | `ECP-CP-I1` | Expired or unapplied promo code | `OLD2025` | **Invalid** | `TC-ECP-06` |
| **Pricing / Coupon (`FR-02`)** | `ECP-CP-I2` | Negative / zero / non-numeric manual extra fee | `-₹150` or `"abc"` | **Invalid** | `TC-ECP-07` |
| **Trade Selection (`FR-04`)** | `ECP-TR-V` | Exact enum `{PLUMBING, ELECTRICAL, CARPENTRY}` | `PLUMBING` | **Valid** | `TC-ECP-08` |
| **Tech Rating (`FR-08`)** | `ECP-RT-V` | Integer `1..5` on `PaidAndClosed` booking | `4` (booking closed) | **Valid** | `TC-ECP-09` |
| **Tech Rating (`FR-08`)** | `ECP-RT-I1` | Score `< 1` or `> 5` or decimal | `0`, `6`, `4.5` | **Invalid** | `TC-ECP-10` |
| **Tech Rating (`FR-08`)** | `ECP-RT-I2` | Rating attempted on `InProgress` or `Cancelled` booking | `5` (not `PaidAndClosed`) | **Invalid** | `TC-ECP-11` |
| **Booking State (`FR-06`)** | `ECP-OTP-I` | Wrong 4-digit Start OTP (`≠ startOtpHash`) | `0000` | **Invalid** | `TC-ECP-12` |

---

## 4. Decision Table: Slot Availability AND Technician Skill Matching

To eliminate dispatch logic bugs across self-service booking and call-centre overrides, all $2^4 = 16$ logical combinations of the four core conditions are systematically collapsed into **9 exhaustive decision rules (`R1`–`R9`)**:

* **Conditions:**
  * `C1`: Requested `TimeSlot` has `availableCapacity > 0` (`Y` / `N`)
  * `C2`: Technician exists with exact `primarySkill == tradeName` AND matching `nagpurZoneCode` (`Y` / `N`)
  * `C3`: Matched Technician live status is `ONLINE` (`Y` / `N`)
  * `C4`: Call-Centre Manual Override invoked (`Y` / `N`)
* **Actions:**
  * `A1`: Acquire `TimeSlot` Soft Lock (`300s` TTL)
  * `A2`: Auto-Assign Top-Ranked Eligible Technician (`AssignmentEngine`)
  * `A3`: Permit Call-Centre Agent Manual Assignment + Mandatory Reason Log
  * `A4`: Suggest Nearest Open Slot / Adjacent Nagpur Zone
  * `A5`: Reject Self-Serve Auto-Booking (`ERR_NO_TECH_OR_SLOT`)

| Rule / Condition | R1 | R2 | R3 | R4 | R5 | R6 | R7 | R8 | R9 |
|---|---|---|---|---|---|---|---|---|---|
| **C1: Slot `availableCapacity > 0`** | **Y** | **Y** | **Y** | **Y** | **Y** | **Y** | **N** | **N** | **N** |
| **C2: Exact Skill & Zone Match** | **Y** | **Y** | **Y** | **Y** | **N** | **N** | — | **Y** | **N** |
| **C3: Technician `ONLINE`** | **Y** | **Y** | **N** | **N** | — | — | — | — | — |
| **C4: Call-Centre Override** | **N** | **Y** | **N** | **Y** | **N** | **Y** | **N** | **Y** | **Y** |
| *Combinations Covered (`Σ = 16`)* | *1* | *1* | *1* | *1* | *2* | *2* | *4* | *2* | *2* |
| **A1: Acquire Soft Lock (`300s`)** | **X** | **X** | — | **X** | — | **X** | — | **X** *(buffer)* | — |
| **A2: Auto-Assign Eligible Tech** | **X** | — | — | — | — | — | — | — | — |
| **A3: Manual Override Assign + Log** | — | **X** | — | **X** | — | **X** *(adj. zone)* | — | **X** *(emergency)* | — |
| **A4: Suggest Next Open Slot/Zone** | — | — | **X** | — | **X** | — | **X** | — | **X** |
| **A5: Reject Self-Serve Booking** | — | — | **X** | — | **X** | — | **X** | — | **X** |
| **Mapped Test Case ID** | `TC-DT-01` | `TC-DT-02` | `TC-DT-03` | `TC-DT-04` | `TC-DT-05` | `TC-DT-06` | `TC-DT-07` | `TC-DT-08` | `TC-DT-09` |

> **Proper Justification:** Without Rule `R5` explicitly verifying `C2` (`primarySkill == tradeName`), a buggy SQL query ignoring trade filtering could send a carpenter to fix a leaking pipe. Without `R4`, `R6`, and `R8`, the Nagpur call centre could not gracefully handle urgent VIP phone bookings when automated shifts appear full.

---

## 5. Simulated Test Execution & Defect Log (20 Defects)

* **System Size Baseline:** QuickFix integrated codebase = **`16.0 KLOC`** (Backend Node/TS APIs `6.5 KLOC` + React Native Mobile Apps `6.8 KLOC` + React Admin Panel `2.7 KLOC`; equivalently **`320 Function Points`** at `50 LOC/FP`).
* **Snapshot Point:** End of Week-18 UAT Audit Gate (comparing defects removed prior to UAT/Beta release vs. defects discovered during UAT).

| Defect ID | Phase Found | Module / Req | Category | Severity | Defect Summary | Status | Removed Pre-UAT? |
|---|---|---|---|---|---|---|---|
| **DEF-01** | Unit/Sprint 2 | `FR-03` Slot Lock | Concurrency | **Critical** | Double-booking occurred when 2 users clicked final `09:00` slot within 50ms | **Closed** | Yes (1) |
| **DEF-02** | Unit/Sprint 2 | `FR-04` Assign | Functional | **High** | Plumber returned in Electrician query when `assignedZones` array empty | **Closed** | Yes (2) |
| **DEF-03** | Sprint 2 QA | `FR-02` Pricing | Boundary | **High** | Price `₹25,000` rejected instead of `₹25,001` due to `<` instead of `<=` | **Closed** | Yes (3) |
| **DEF-04** | Sprint 2 QA | `FR-03` Slot Time | Boundary | **Medium** | `20:00` upper boundary slot grayed out in Customer App time picker | **Closed** | Yes (4) |
| **DEF-05** | Integration | `FR-01` Auth | Security | **Critical** | OTP verification endpoint lacked rate-limit after 5 failed attempts | **Closed** | Yes (5) |
| **DEF-06** | Integration | `FR-06` State | Functional | **High** | Technician able to trigger `Completed` before `verifyStartOTP()` passed | **Closed** | Yes (6) |
| **DEF-07** | Integration | `FR-09` Override | Functional | **Medium** | Call-Centre override allowed double-booking already `BUSY` technician | **Closed** | Yes (7) |
| **DEF-08** | Sprint 3 QA | `FR-10` Tech App | Usability | **High** | Offline SQLite queue re-sent duplicate `EnRoute` webhook on reconnect | **Closed** | Yes (8) |
| **DEF-09** | Sprint 3 QA | `FR-05` Telemetry | Performance | **Medium** | GPS polling drained 18%/hr battery; throttled interval to 15s active only | **Closed** | Yes (9) |
| **DEF-10** | Sprint 3 QA | `FR-07` Payment | Security | **Critical** | PSP webhook handler accepted payload with missing `X-Signature` header | **Closed** | Yes (10) |
| **DEF-11** | Beta System | `NFR-02` Load | Performance | **High** | Slot availability query spiked to `p95 = 2.4s` at 500 users (index added) | **Closed** | Yes (11) |
| **DEF-12** | Beta System | `FR-02` Pricing | Functional | **Medium** | Peak-slot surcharge doubled when coupon applied before GST calc | **Closed** | Yes (12) |
| **DEF-13** | Beta System | `FR-08` Rating | Functional | **Low** | Rating modal appeared on `Cancelled` booking screen | **Closed** | Yes (13) |
| **DEF-14** | Beta System | `FR-10` Onboarding | Security | **High** | Unverified KYC technician able to toggle `ONLINE` via direct REST call | **Closed** | Yes (14) |
| **DEF-15** | Beta System | `FR-07` Invoice | Functional | **Medium** | GST 18% split rounding mismatch (`₹0.02`) on ₹199 minimum visit bill | **Closed** | Yes (15) |
| **DEF-16** | Beta System | `FR-11` Migration | Data Integrity | **High** | Legacy Excel importer silently dropped rows with `+91 ` whitespace | **Closed** | Yes (16) |
| **DEF-17** | Beta System | `FR-05` Tracking | UI | **Low** | Marathi street labels clipped on 5-inch Redmi test phone | **Closed** | Yes (17) |
| **DEF-18** | Beta Exit | `FR-04` Cascade | Functional | **Medium** | 3rd cascade timeout left booking in `SlotLocked` 45s too long | **Fixed** | Yes (18) |
| **DEF-19** | **UAT (Wk 16)** | `FR-11` Recon | Functional | **Medium** | Cash-collected settlement batch export missed midnight IST boundary row | **Fixed** *(retest)* | No (UAT #1) |
| **DEF-20** | **UAT (Wk 17)** | `FR-10` Tech UI | UI | **Low** | Long customer landmark text wraps behind "Start OTP" button in Hindi mode | **Open** *(Wk 19 fix)* | No (UAT #2) |

*Note on Status Mix:* `17` **Closed** + `2` **Fixed** (`DEF-18`, `DEF-19`) + `1` **Open** (`DEF-20`, Low severity UI polish) = **`20` Total Defects** (`0` Open Critical/High defects).

---

## 6. QA Metrics Calculation (Step-by-Step Math)

### 6.1 Defect Density Calculation
$$\text{Defect Density (KLOC)} = \frac{\text{Total Logged Defects}}{\text{System Size (KLOC)}} = \frac{20}{16.0} = \mathbf{1.25\text{ defects / KLOC}}$$

$$\text{Defect Density (Function Points)} = \frac{20}{320\text{ FP}} = \mathbf{0.0625\text{ defects / FP}}$$

* **Breakdown:** Pre-UAT testing caught `18 / 16.0 = 1.125 defects/KLOC`, leaving only `2 / 16.0 = 0.125 defects/KLOC` to reach UAT (with `0` Critical/High defects escaping into UAT).

### 6.2 Defect Removal Efficiency (DRE) Calculation
Using the formal SEPM DRE equation:

$$\text{DRE} = \frac{\text{Defects Removed Before Release}}{\text{Defects Removed Before Release} + \text{Defects Found in UAT/Production}} \times 100$$

Substituting observed defect log counts (`Defects Removed Before UAT Release = 18`, `Defects Found in UAT = 2`):

$$\text{DRE} = \frac{18}{18 + 2} \times 100 = \frac{18}{20} \times 100 = \mathbf{90.00\%}$$

### 6.3 Quality Readiness Interpretation (*With Proper Justification*)
* **Benchmarked Readiness:** A `90.00%` DRE combined with `1.25 defects/KLOC` and **zero Critical/High open defects** passes the **Milestone 4 UAT quality gate** for a new ₹18L marketplace build (industry typical outsourced Web/Mobile baseline sits around 80–85% DRE and 1.5–3.0 defects/KLOC).
* **Mandatory Pre-Go-Live Action:** Although `DEF-20` is Low severity (cosmetic Hindi label wrapping), closing `DEF-20` and verifying `DEF-19`'s midnight IST ledger query in Week 19 elevates pre-Go-Live closure to 100% before releasing the final **₹2,70,000** Milestone 5 payout.
