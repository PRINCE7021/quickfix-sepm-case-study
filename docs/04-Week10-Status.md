# Deliverable 4: Week-10 Outcome-Based Status Report

**Project:** QuickFix — Home Services Booking Marketplace (Case Study No. 62)  
**Reporting Cutoff:** End of Week 10 (Midpoint of Build Phase Weeks 7–14, prior to M3 Beta @ Week 14)  
**Prepared By:** Prince Singh (Roll No. `150096725168`)  

---

## 1. Executive Variance Analysis (Mandatory Given Data)

At Week 10, the outsourced agency submitted a status email asserting **"Development 70% complete."** Applying the owner's outcome-based governance protocol (counting only user stories deployed to staging, tested, and formally accepted against Definition of Done criteria), the true project state reveals a critical reporting discrepancy:

| Progress Metric | Value | Basis / Calculation | Governance Interpretation |
|---|---|---|---|
| **Agency Claimed Completion** | **70.0%** | Self-reported activity estimate (`0.70 × 40 = 28` story equiv.) | Unverified "lines written / screens mocked" vanity metric |
| **Actual Accepted Completion** | **55.0%** | **`22 / 40`** user stories formally accepted on staging = `55.0%` | Only verified, tested, demonstrable value counts as done |
| **Reporting Gap (Overstatement)** | **15.0% points** | `70.0% - 55.0% = +15.0%` agency overstatement (`-15.0%` variance) | **6 user stories behind claim** (`28 - 22 = 6 stories`) |
| **Baseline Planned @ Week 10** | **65.0%** | Sprint 1 (`12`) + Sprint 2 (`14`) = **`26 / 40`** planned stories | True baseline shortfall = **4 stories (`-10.0%` vs. plan)** |
| **M3 Build Budget at Risk** | **₹6,30,000** | Week-14 Beta Release payout (`35%` of `₹18,00,000`) | Payout strictly blocked unless `40/40` Must/Should criteria pass |

![Week-10 Outcome Burn-Up and Earned Value Variance](../diagrams/09_week10_burnup_variance.png)

---

## 2. Earned Value Management (EVM) Audit at Week 10

To translate user-story counts into financial accountability for the owner:

* **Signed Prior Milestones (Completed):**
  * M1 (Week 3, SRS): `₹1,80,000` (100% earned & paid)
  * M2 (Week 6, Design): `₹2,70,000` (100% earned & paid)
  * Cumulative Paid to Date = **`₹4,50,000` (25.0% of ₹18,00,000)**.
* **Active Build Scope (M3 Beta Release Budget = `₹6,30,000` across `40` User Stories, Weeks 7–14):**
  * **Value per Accepted Story:** `₹6,30,000 / 40 = ₹15,750 / story`.
  * **Planned Value at Week 10 (`PV_build`):** `26 stories (65.0%) × ₹15,750` = **`₹4,09,500`** *(Cumulative Project `PV_total = ₹4,50,000 + ₹4,09,500 = ₹8,59,500`)*.
  * **Earned Value at Week 10 (`EV_build`):** `22 stories (55.0%) × ₹15,750` = **`₹3,46,500`** *(Cumulative Project `EV_total = ₹4,50,000 + ₹3,46,500 = ₹7,96,500`)*.
  * **Agency-Claimed Implied Value:** `28 stories (70.0%) × ₹15,750` = **`₹4,41,000`** *(Illusory `₹94,500` phantom progress over `EV_build`)*.
  * **Schedule Variance (`SV = EV - PV`):** `₹3,46,500 - ₹4,09,500` = **`-₹63,000`** (`4` stories behind baseline schedule).
  * **Build-Phase Schedule Performance Index (`SPI_build = EV / PV`):** `22 / 26` = **`0.846`** *(Cumulative Project `SPI_total = 7,96,500 / 8,59,500 = 0.927`)*.
  * **Forecasting Risk:** At Weeks 7–10 burn velocity (`22 stories / 4 weeks = 5.5 stories/week`), finishing the remaining `18` stories takes `18 / 5.5 = 3.27 weeks` (ending mid-Week 14), compressing full E2E integration & regression testing (`Activity H`) from `1.0 week` down to `< 0.73 weeks`—directly elevating **Risk R-02 (Agency Misses Beta, P=0.4, I=8, E=3.2)**.

---

## 3. Story-Level Acceptance Audit Snapshot (40 User Stories)

| FR Area | Total Stories | Accepted @ Wk 10 | Pending / Unverified (`18`) | Audit Observation |
|---|---|---|---|---|
| **FR-01** Auth & OTP | 3 (`US-01..03`) | **3** | 0 | Fully working across Android/Web |
| **FR-02** Catalog & Pricing | 4 (`US-04..07`) | **4** | 0 | BVA price rules verified |
| **FR-03** Slot Lock (`300s`) | 4 (`US-08..11`) | **3** | 1 (`US-11` race lock recovery) | Redis TTL test failed under 100 threads |
| **FR-04** Auto Assignment | 4 (`US-12..15`) | **3** | 1 (`US-15` 60s cascade fallback) | Cascade timeout UI incomplete |
| **FR-05** Live GPS ETA | 3 (`US-16..18`) | **1** | 2 (`US-17`, `US-18` background battery) | Only mock pin shown; live stream unintegrated |
| **FR-06** Job Status & OTP | 4 (`US-19..22`) | **3** | 1 (`US-22` extra parts approval) | Start OTP works; parts modal missing |
| **FR-07** Payments & GST | 4 (`US-23..26`) | **1** | 3 (`US-24..26` webhook/split/PDF) | Blocked on sandbox webhook creds (`ISS-04`) |
| **FR-08** Ratings & Reviews | 3 (`US-27..29`) | **0** | 3 (`US-27..29`) | Not yet started (Could-Have buffer) |
| **FR-09** Call-Centre Override | 4 (`US-30..33`) | **2** | 2 (`US-32`, `US-33` SMS & audit) | Phone booking form built; SMS dispatch pending |
| **FR-10** Tech Onboarding/Toggle | 3 (`US-34..36`) | **2** | 1 (`US-36` offline SQLite queue) | Online toggle works; offline buffer untested |
| **FR-11** Admin Recon & Migration | 4 (`US-37..40`) | **0** | 4 (`US-37..40`) | Scheduled Weeks 11–13 |
| **Total** | **40 Stories** | **22 Accepted (55.0%)** | **18 Remaining (45.0%)** | **6 stories claimed as "coded" failed QA/integration** |

---

## 4. Critique of Activity-Based Reporting (*With Proper Justification*)

Why must the QuickFix owner reject `"Development 70% complete"` immediately?

1. **The "90% Done" Illusion (Hidden Integration Debt):** Activity-based reporting counts *effort expended* (UI screens drawn, local unit stubs committed on developer laptops) rather than *working software*. In QuickFix's case, the 6 unaccepted stories claimed by the vendor (`US-11`, `US-15`, `US-17`, `US-24`, `US-32`, `US-36`) have frontend screens completed, **but lack backend integration, concurrency locking, or error handling**—meaning the hardest 20% of engineering work remains hidden.
2. **Masks Critical-Path Bottlenecks:** Activity averaging treats an unintegrated payment webhook (`FR-07`, high complexity) as equivalent to a simple static profile page (`FR-01`). It conceals the fact that **0 of 4 Admin Reconciliation stories (`FR-11`)** and only **1 of 4 Payment stories (`FR-07`)** are accepted with just 4 weeks left until Milestone 3.
3. **Zero Contractual Enforceability:** A subjective percentage cannot be audited at a sign-off gate. Outcome-based tracking using **Binary Accepted User Stories** (`Accepted = 1`, `Not Accepted = 0`) eliminates partial credit gaming and gives the non-technical owner an unmistakable truth gauge: `22` working features demonstrated vs. `18` unfinished.

---

## 5. Corrective Action Plan & Contractual Controls Before Week 14 Beta

To recover the **4-story baseline slip** (`SPI = 0.846`) and protect the **₹6,30,000 Milestone 3 Beta gate**:

1. **Enforce Binary Definition of Done (DoD) Immediately:** Effective Week 11, no story counts toward weekly burn-up unless: (a) code is merged to `staging`, (b) API/UI integration passes QA tests without Sev-1/Sev-2 defects, and (c) the Owner/Consultant signs off during the Friday 45-minute staging demo.
2. **Mandatory Weekly Recovery Targets (Weeks 11–14):** Velocity must rise from `5.5` stories/week to **`≥ 6.0` stories/week** across Weeks 11–13 (`18` stories cleared by end of Week 13, reserving all of Week 14 strictly for E2E regression, `k6` load testing, and Beta stabilization).
3. **MoSCoW Scope Protection Valve (Pre-Agreed Contingency):** Prioritize **all 13 remaining Must-Have & high-risk Should-Have stories** (`FR-03`, `FR-04`, `FR-05`, `FR-06`, `FR-07`, `FR-09`, `FR-10`, `FR-11`) in Weeks 11–12. If velocity slips below 5.5/week by Week 12 audit, invoke the MoSCoW valve to ship **core 1–5 star prompt only** for `FR-08` and defer rich text review moderation/leaderboards (`US-28`, `US-29`) to Week 19 without delaying Beta.
4. **Strict Milestone 3 Financial Holdback Rule:** Issue formal written notice that **₹6,30,000 (35%) will NOT be released** on partial/activity metrics; 100% of Must-Have + Should-Have Beta scope and automated NFR checks (`p95 ≤ 1.5s`, `0%` race-condition double booking) must pass in staging.
5. **Escalate Blocker `ISS-04` (PSP Sandbox Credentials):** Owner/PM to secure Razorpay/UPI sandbox keys within 48 hours (`Week 10 + 2 days`) so `FR-07` payment testing starts Day 1 of Week 11.
