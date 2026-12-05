# Deliverable 6: Risk Register, RMMM Plan & Project Closure Note

**Project:** QuickFix — Home Services Booking Marketplace (Case Study No. 62)  
**Contract Scope:** ₹18,00,000 Fixed-Price | 20 Weeks | Outsourced Agency Governance  
**Prepared By:** Prince Singh (Roll No. `150096725168`)  

---

## 1. Probability-Impact Matrix & Exposure-Ranked Risk Register

All four core project and vendor risks use the exact given Probabilities ($P \in [0, 1]$) and Impacts ($I \in [1, 10]$), ranked in descending order of **Risk Exposure ($E = P \times I$)**:

![Monochrome Risk Probability Impact Matrix](../diagrams/10_risk_pi_matrix.png)

| Rank | Risk ID | Risk Statement | Prob ($P$) | Impact ($I$) | Exposure ($P \times I$) | Risk Owner | Response Strategy | Contractual Clause | Project Response |
|---|---|---|---|---|---|---|---|---|---|
| **1** | **R-01** | **Technicians refuse to use app** (prefer phone dispatch / fear digital friction) | **0.5** | **7** | **3.5** *(Critical)* | **QuickFix Owner & Ops Lead** | **Mitigate** | Agency must deliver bilingual Marathi/Hindi UI (`NFR-05`) + 2 on-site Nagpur training sessions inside M5 (`₹2.7L` gate) | Conduct Week-2 field co-design, ≤3-tap UX, offline SQLite sync, and 2-week incentive/onboarding champion rollout |
| **2** | **R-02** | **Agency misses Week-14 Beta release** (vendor slip; compounded by Wk-10 `-15%` gap) | **0.4** | **8** | **3.2** *(Critical)* | **Owner's IT PM (Consultant)** | **Mitigate / Transfer** | **100% holdback on M3 (`₹6,30,000`)** until Beta passes DoD; `0.5%/week` SLA delay penalty (capped at 5%) + step-in source escrow | Weekly Friday story acceptance demos, daily burn-up tracking, and MoSCoW deferral valve for `FR-08` extras |
| **3** | **R-03** | **Pricing disputes** (customer vs. technician disagreement on visit fee vs. repair cost) | **0.3** | **5** | **1.5** *(Medium)* | **Business Owner & BA** | **Mitigate / Avoid** | SRS M1 locks itemized rate-card schema + mandatory customer in-app approval for extra parts inside `FR-02`/`FR-06` | Enforce transparent upfront estimate, `₹199–₹25,000` range guard, and 4-digit OTP + digital approval before work |
| **4** | **R-04** | **Payment reconciliation errors** (mismatch between UPI/Card PSP, Cash & tech payouts) | **0.2** | **7** | **1.4** *(Medium)* | **Admin / Finance Lead & Agency Tech Lead** | **Mitigate / Transfer** | Agency bears defect-warranty liability (`30 days` post-M5) for ledger rounding/webhook failures; mandatory HMAC + automated recon (`FR-11`) | Nightly automated PSP-to-ledger reconciliation job (`> ₹0.01` discrepancy triggers instant `UNRECONCILED_ALERT`) |

---

## 2. Active Issue Log (Strictly Separated From Future Risks)

> **Proper Governance Justification (Why Risks and Issues Must Never Be Mixed):** A **Risk** is a *potential future event* carrying uncertainty ($0 < P < 1$) managed proactively via RMMM contingency budgets and contractual clauses. An **Issue** is a *certain, already-occurred problem* ($P = 1.0$) requiring immediate corrective action, assigned owners, and target resolution dates. Mixing them confuses contingency planning with urgent execution triage.

| Issue ID | Date Logged | Issue Description (Already Occurred) | Severity | Owner | Immediate Corrective Action & Status |
|---|---|---|---|---|---|
| **ISS-01** | **Week 10** | **15.0% Reporting Gap / 4-Story Baseline Slip:** Agency claimed 70% dev complete while only `22/40` (`55.0%`) stories passed acceptance (`SPI = 0.846`). | **High** | IT PM + Agency PM | **In Progress:** Enforced binary DoD demos, weekly `≥6`-story recovery plan, and formal M3 `₹6.30L` holdback notice. |
| **ISS-02** | **Week 4** | **Legacy Nagpur Spreadsheet Corruption:** Audit of `4,200` historical Excel rows found 14% duplicate phones and inconsistent area names. | **Medium** | Call-Centre Lead + DevOps | **Resolved (Wk 9):** Built normalization regex + deduplication dry-run ETL (`Activity I`) before UAT data load. |
| **ISS-03** | **Week 6** | **Incomplete Technician KYC Packets:** 9 of 35 active legacy technicians lacked digital Aadhaar/bank passbook scans for payout onboarding. | **Medium** | QuickFix Owner | **In Progress (Due Wk 13):** Scheduled Saturday office KYC collection camp at Sitabuldi office; gated `ONLINE` toggle on `FR-10`. |
| **ISS-04** | **Week 9** | **Delayed Payment Gateway Sandbox Credentials:** Merchant aggregator KYC delayed live webhook testing for `FR-07` (`US-24..26`). | **High** | QuickFix Owner + Backend Lead | **Escalated (Due Wk 10+2d):** Owner submitting GST registration certificate directly to PSP; mock webhook harness active meanwhile. |

---

## 3. Detailed RMMM Plans for Top 3 Exposure Risks

### 3.1 RMMM Plan 1 — `R-01`: Technicians Refuse to Use App ($P=0.5, I=7 \rightarrow E=\mathbf{3.5}$)
* **Risk Mitigation (Proactive Prevention):**
  1. Design Technician App strictly for **Marathi / Hindi / English** toggle with voice-assisted alert tones and large touch targets (`≤ 3 taps` from alert to `EnRoute`, `NFR-05`).
  2. Embed **offline SQLite queue** so signal loss inside Nagpur apartments/basements never drops job updates or forces technician re-entry.
  3. Involve 5 respected senior plumbers/electricians in Week-5 prototype walkthroughs and appoint them as paid "Zone Champions."
* **Risk Monitoring (Early Warning Indicators):**
  * Track % of jobs completed via Technician App vs. emergency Call-Centre phone fallback during Week-15–17 UAT pilot.
  * **Trigger Threshold:** App adoption `< 80%` among active technicians or `> 15%` manual status overrides by Call-Centre in Week 16.
* **Risk Management & Contingency (If Triggered):**
  * Conduct mandatory 1-on-1 Sitabuldi office refresher clinic; institute a 60-day ₹25/job digital-completion micro-bonus (`100%` OTP + digital update compliance) funded from operational savings; keep Call-Centre Override (`FR-09`) active as temporary bridge without dropping customer service.

### 3.2 RMMM Plan 2 — `R-02`: Agency Misses Week-14 Beta Release ($P=0.4, I=8 \rightarrow E=\mathbf{3.2}$)
* **Risk Mitigation (Proactive Prevention):**
  1. Lock Milestone 1 (`₹1.8L`) and Milestone 2 (`₹2.7L`) early to prevent rework during build.
  2. Replace agency monthly slides with weekly Friday live-staging story acceptance burn-up tracking (`40` defined stories).
  3. Keep `₹13,50,000` (75% of contract value) unspent prior to Beta delivery and enforce weekly Git commits to an owner-controlled repository.
* **Risk Monitoring (Early Warning Indicators):**
  * Weekly `SPI_build = EV / PV` on the 40-story burn-up chart (`Deliverable 4`).
  * **Trigger Threshold:** `SPI_build < 0.90` at any sprint boundary (already triggered at Week 10 where `SPI = 0.846`).
* **Risk Management & Contingency (If Triggered):**
  * Freeze `₹6,30,000` M3 payout immediately until exit criteria pass; invoke MoSCoW valve (`Could-Have` items `US-28/29` deferred to Week 19) to save 1 developer-week; enforce contractual `0.5%/week` delay SLA penalty after 7-day grace period; retain right to engage backup local Nagpur/Pune team using escrow source repo if slip exceeds 3 weeks.

### 3.3 RMMM Plan 3 — `R-03`: Pricing Disputes ($P=0.3, I=5 \rightarrow E=\mathbf{1.5}$)
* **Risk Mitigation (Proactive Prevention):**
  1. Standardize rate cards in `ServiceCategory` (`₹199–₹25,000` bounds) with mandatory upfront price estimate display before slot lock (`FR-02`).
  2. Require in-app customer digital confirmation (or SMS approval OTP for call-centre bookings) before a technician adds any extra spare-parts charge beyond base visit fee (`FR-06`).
* **Risk Monitoring (Early Warning Indicators):**
  * Monitor Dispute Rate (`Disputed Bookings / Completed Bookings`) and average ticket variance (`finalAmount - estimatedAmount`) during UAT and post-launch.
  * **Trigger Threshold:** Dispute rate `> 3%` in any weekly cohort or variance `> 25%` on > 5 jobs/week.
* **Risk Management & Contingency (If Triggered):**
  * Freeze technician payout for disputed ticket pending Admin review (`FR-11`); Admin issues partial credit/refund inside 24 hours; tighten spare-parts price ceiling dropdowns so technicians select pre-approved item prices rather than typing arbitrary amounts.

---

## 4. Week-20 Go-Live Acceptance Checklist & Project Closure Note

### 4.1 Final Owner Sign-Off Checklist (Milestone 5 — `₹2,70,000` Release Gate)
- [ ] **Production Deployment:** Customer App (Play Store/App Store), Technician App, and Admin Panel live on production cloud (`NFR-01 ≥ 99.5%` monitor active).
- [ ] **All Critical/High Defects Closed:** `0` Open Sev-1/Sev-2 defects; Week-19 polish (`DEF-19`, `DEF-20`) verified closed (`DRE ≥ 90%`).
- [ ] **Legacy Cutover Verified:** All active Nagpur customer records, verified rate cards, and KYC-cleared technicians live (`≥ 99.9%` reconciliation).
- [ ] **Source Code & IP Transfer:** Complete Git repositories, environment secrets, cloud root ownership, and API documentation transferred to QuickFix Owner account.
- [ ] **Field Readiness:** Call-centre staff (3/3) and active Nagpur technicians trained via recorded Marathi/Hindi walkthroughs.
- [ ] **Warranty Activation:** 30-day post-Go-Live defect warranty SLA signed and active before final `₹2,70,000` wire.

### 4.2 Executive Lessons Learned (For the First-Time Software Owner)
1. **Never Sign Vague Requirements or Effort-Only Contracts:** Quantitative NFRs (`p95 ≤ 1.5s`, `0%` double-booking) and deliverable-gated milestones (`₹18L` split across M1–M5) saved the owner from paying `70%` cash for `55%` finished software at Week 10.
2. **Count Accepted Stories, Not Hours or Percentage Claims:** Activity reporting hides unintegrated code (`6-story gap`). Weekly staging demos against an agreed backlog give non-technical owners immediate factual visibility.
3. **Design Around Field Reality Before Coding:** Including Call-Centre Override (`FR-09`) and Bilingual/Offline Technician design (`NFR-05`) protected legacy revenue and directly countered workforce adoption risk (`R-01`).
4. **Separate Future Risks From Current Issues:** Keeping `ISS-01..04` in an action-oriented Issue Log while managing `R-01..04` via RMMM contingency contracts prevented urgent fires from derailing long-term vendor governance.
