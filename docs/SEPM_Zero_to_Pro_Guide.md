# SEPM Zero-to-Pro Study & Viva-Voce Master Guide

**Reference Case Study:** Case Study No. 62 — *QuickFix: Home Services Booking Marketplace*  
**Student:** Prince Singh | **Roll Number:** `150096725168` | **GitHub:** [`@PRINCE7021`](https://github.com/PRINCE7021)  
**Subject:** Software Engineering & Project Management (B.Tech CSE 2025–29, Semester III)  
**Institution:** School of Future Tech, ITM Skills University, Kharghar, Navi Mumbai  

---

## How to Use This Guide

If you are starting **from zero knowledge** of Software Engineering & Project Management (SEPM), read Modules 1–7 in order. Every concept follows a three-step learning loop:
1. **Plain-English Intuition:** Think of the concept as an everyday real-world situation before learning any jargon.
2. **Formal SEPM Theory & Formulas:** Exact textbook definitions, diagrams, classifications, and mathematical equations expected in university exams.
3. **QuickFix Case Study Application:** Immediate worked proof using the exact numbers, UML classes, schedule math, QA metrics, and risk register from **Case Study No. 62 (`₹18,00,000` | `20 Weeks` | Nagpur Operations)**.

Finish with **Module 8 (Top 25 Viva-Voce Questions & Model Answers)** to test yourself aloud before your project evaluation.

### Quick Master Cheat-Sheet (Numbers You Must Know Cold in Viva)
| Metric / Artifact | Exact QuickFix Baseline Figure |
|---|---|
| **Contract Budget & Duration** | **`₹18,00,000` (₹18 Lakh)** fixed price over **`20 Weeks`** |
| **5 Payment Milestones** | **M1 (Wk 3, 10%):** `₹1,80,000` · **M2 (Wk 6, 15%):** `₹2,70,000` · **M3 (Wk 14, 35%):** `₹6,30,000` · **M4 (Wk 18, 25%):** `₹4,50,000` · **M5 (Wk 20, 15%):** `₹2,70,000` |
| **SRS Scope** | **11 FRs (`FR-01..FR-11`)**, **6 Quantitative NFRs (`NFR-01..NFR-06`)**, **40 User Stories (`US-01..US-40`)** |
| **Critical Path** | **`A → B → C → E → G → H → J → K`** = `1+2+3+5+2+1+4+2 =` **`20 Weeks`** (Float = `0w`; non-critical floats: `D=2w`, `F=1w`, `I=8w`) |
| **Week-10 Audit** | Agency claimed **`70.0%`** (`28` equiv.); Actual = **`22/40 = 55.0%`**; Gap = **`15.0%` (`6` stories)**; `EV_build = ₹3,46,500`, `PV_build = ₹4,09,500`, `SV = -₹63,000`, `SPI_build = 0.846` |
| **QA Metrics** | Code size = **`16.0 KLOC`** (`320 FP`); Total Defects = **`20`** (`18` pre-UAT + `2` UAT); **Defect Density = `1.25 defects/KLOC`**; **DRE = `90.00%`** |
| **Risk Exposure (`E = P × I`)** | **Rank 1 (`R-01`):** Techs refuse app (`0.5×7 = 3.5`) · **Rank 2 (`R-02`):** Miss Beta (`0.4×8 = 3.2`) · **Rank 3 (`R-03`):** Pricing disputes (`0.3×5 = 1.5`) · **Rank 4 (`R-04`):** Recon errors (`0.2×7 = 1.4`) |

---

## Module 1: Foundations of Software Engineering & SDLC Models

### 1.1 Software Engineering vs. Coding (The Intuition)
Imagine building a 10-story apartment tower versus welding a backyard shed. For a shed, you just grab bricks and start building ("coding"). If you try building a 10-story tower without blueprints, soil testing, structural sign-offs, electrical conduits, or safety inspections, it collapses halfway up—or costs 3× your budget to rebuild.

* **Coding (Programming):** Writing instructions in a language (JavaScript, Python, Java) so a computer executes a single feature on one machine.
* **Software Engineering (IEEE Std 610.12 Definition):** *"The application of a systematic, disciplined, quantifiable approach to the development, operation, and maintenance of software; that is, the application of engineering to software."*
* **Software Project Management (SPM):** Planning, estimating, scheduling, tracking, governing vendors/teams, and managing risks so that software finishes **on time, within budget, and at accepted quality**.

#### Why Big Software Projects Fail Without Process
1. **Ambiguous Requirements ("Moving Goalposts"):** Developers assume one thing; the client expects another.
2. **Vanity Progress Reporting:** Teams report *"70% coding done"* while nothing actually connects end-to-end.
3. **Scope Creep:** Uncontrolled feature additions blow past the deadline and money.
4. **Late Integration & Testing:** Bugs found in Week 18 cost **10× to 100×** more to fix than bugs caught during Week 3 SRS review.

> **QuickFix Mapping:** The Nagpur owner has never managed software before and is paying an agency **₹18,00,000**. Without SEPM controls, the owner wouldn't know what to verify before signing checks or how to catch that `"70% complete"` at Week 10 was actually only `55.0%` accepted software.

---

### 1.2 SDLC Models Compared (From Classical to Modern)

A **Software Development Life Cycle (SDLC)** defines the stages software goes through from idea to retirement: *Requirements → Design → Implementation → Testing → Deployment → Maintenance*.

| SDLC Model | How It Works (Plain English) | Strengths | Weaknesses | Fit for QuickFix? |
|---|---|---|---|---|
| **Waterfall** | Sequential phases like steps of a waterfall; Phase $N+1$ starts only after Phase $N$ is frozen and signed off. | Clear milestone sign-offs (`M1` Req, `M2` Design), fixed budget clarity. | Rigid if field feedback changes UI; working software arrives very late. | Partial — great for contractual payment gates, too rigid alone for mobile UX. |
| **V-Model** | Verification & Validation parallel "V" shape: every design/spec phase pairs directly with a test phase (SRS ↔ UAT, High-Level Design ↔ Integration Test). | Forces testable requirements early (RTM + BVA/Decision Tables before release). | Assumes requirements never evolve mid-project. | Partial — inspired QuickFix's strict RTM and M1/M4 traceability. |
| **Incremental** | Delivers software in working slices (e.g., Booking first, then Live Tracking, then Admin Recon). | Early tangible value; lowers integration shock. | Requires clean modular architecture (`ISlotReservationPort`) from Day 1. | Good — matches Sprint-by-Sprint delivery. |
| **Spiral** | Iterative loops combining engineering with explicit **Risk Analysis** at every turn (Boehm). | Ideal when vendor, adoption, or tech risks are high. | Management overhead if poorly documented. | Partial — risk-driven gates inspired QuickFix's Week-10 audit & RMMM. |
| **Agile / Scrum** | Short 2-week sprints shipping tested, demoable **User Stories** against a prioritized backlog. | Exposes real progress weekly; adapts rapidly to field feedback. | Weak fixed-price contracts if scope isn't bounded (`MoSCoW` + milestones). | Partial — pure Agile lacks upfront fixed-price owner sign-off gates. |

### 1.3 Why QuickFix Uses a **Hybrid Milestone-Gated Agile Model**
* **Plain-English Idea:** We take the **best contractual protections of Waterfall/V-Model** (5 formal fixed-price payment gates: Requirements M1, Design M2, Beta M3, UAT M4, Go-Live M5 + RTM traceability) and combine them with **Agile Scrum execution inside the Build phase** (40 User Stories built and demonstrated weekly in staging sprints with MoSCoW prioritization).
* **Viva Punchline:** *"Pure Waterfall hides bugs until Week 14; pure Agile without milestone gates leaves a first-time owner unprotected on a ₹18 lakh fixed quote. QuickFix uses **Milestone-Gated Hybrid Agile**: contractual sign-offs at M1–M5 protect the money, while weekly accepted user-story burn-ups expose vendor reality."*

---

## Module 2: Requirements Engineering & IEEE 830 SRS

### 2.1 Requirements Elicitation (Finding Out What People *Actually* Need)
**Intuition:** If you ask only the business owner what the app needs, you will miss why technicians hate typing on tiny screens on ladders or why elderly Nagpur callers still phone the office.

**Three Elicitation Techniques Applied in QuickFix (Weeks 1–2):**
1. **Semi-Structured Interviews:** Talking directly to all user groups:
   * **Customers (`n = 12`):** Revealed anxiety over not knowing when technicians arrive (`FR-05`) and post-job price arguments (`FR-02`).
   * **Technicians (`n = 10`: 4 plumbers, 3 electricians, 3 carpenters):** Revealed fear of English-only multi-screen apps and poor 4G inside basements (`NFR-05`: Marathi/Hindi toggle, ≤3 taps, SQLite offline buffer).
   * **Call-Centre Staff (`n = 3`) & Owner (`n = 1`):** Revealed spreadsheet double-booking (`FR-03`) and continuing phone orders (`FR-09`).
2. **Document & Artifact Analysis:** Inspecting **6 months of call-log Excel spreadsheets (`~4,200` rows)**, carbon-copy paper job slips, rate cards, and WhatsApp dispatch logs—revealing `14%` duplicate phone numbers and inconsistent Nagpur area names (`ISS-02`).
3. **Observation (Contextual Inquiry):** Watching call-centre staff log calls live during morning peaks to time dispatch delays (~25 mins manually vs. <2 mins automated).

---

### 2.2 Functional Requirements (`FR`) vs. Non-Functional Requirements (`NFR`)

| Aspect | Functional Requirements (FR) | Non-Functional Requirements (NFR) |
|---|---|---|
| **What it asks** | **WHAT** the system does (features, buttons, workflows, inputs → outputs). | **HOW WELL** the system performs (speed, uptime, security, scale, usability, integrity). |
| **Failure effect** | Missing a feature. | System exists, *but nobody can use or trust it* (crashes, leaks cards, double-books). |
| **Golden IEEE 830 Rule** | Unambiguous input, logic, output, acceptance criteria. | **STRICTLY QUANTITATIVE!** Never write *"system shall be fast"* or *"user-friendly"*. |

#### QuickFix's 11 FRs & 6 Quantitative NFRs
* **11 Functional Requirements (`FR-01` to `FR-11`):**
  * `FR-01`: Registration & `+91` 6-digit OTP Verification (5-fail lockout).
  * `FR-02`: Service Catalog (`PLUMBING`, `ELECTRICAL`, `CARPENTRY`) & Dynamic Pricing (`₹199–₹25,000` instant bounds + 18% GST).
  * `FR-03`: Real-Time Slot Selection (`08:00–20:00 IST`) & `300s` atomic soft-lock.
  * `FR-04`: Automated Skill-Based & Zone-Based Technician Assignment (`60s` cascade up to 3 candidates).
  * `FR-05`: Live Arrival Tracking & `15s` GPS ETA telemetry.
  * `FR-06`: Job State Updates & 4-digit customer **Start OTP** handshake + approved extra spare parts.
  * `FR-07`: Digital Payments (UPI/Card/Cash), HMAC-SHA256 webhook verification, split payout & PDF GST Invoice.
  * `FR-08`: Post-closure `1–5` star Customer Ratings & reviews (`PaidAndClosed` only).
  * `FR-09`: Call-Centre Manual Booking & Technician Override (SMS OTP for phone callers).
  * `FR-10`: Technician KYC Onboarding & single-tap `ONLINE/BUSY/OFFLINE` toggle.
  * `FR-11`: Admin Reconciliation Dashboard (`> ₹0.01` alert), dispute handling & legacy Excel importer.
* **6 Measurable NFRs (`NFR-01` to `NFR-06`):**
  1. **`NFR-01` Availability:** `≥ 99.5%` uptime during `07:00–22:00 IST` (`≤ 27 min` unplanned outage/month); `RTO ≤ 15 min`, `RPO ≤ 5 min`.
  2. **`NFR-02` Response Time:** At `500 concurrent users` & `50 bookings/min`, `p95 ≤ 1.5s` (slot/price lookup), `p95 ≤ 2.5s` (booking + assign), `p95 ≤ 2.0s` (Admin ledger), mobile cold start `≤ 3.0s`.
  3. **`NFR-03` Payment Security:** `0` raw cards/CVV/PINs stored (PCI-DSS Level 1 tokenization), `TLS 1.3`, `AES-256` PII encryption, JWT `≤ 15 min`, `100%` invalid HMAC webhooks rejected.
  4. **`NFR-04` Scalability:** Scales horizontally to `2,500` daily bookings, `10,000` households, `500` technicians (5× baseline) with `< 10%` `p95` latency degradation.
  5. **`NFR-05` Field Usability & Offline:** `≤ 3 taps` per action, Marathi/Hindi/English toggle, WCAG AA contrast `≥ 4.5:1`, local SQLite queue buffering `20` state transitions (`< -110 dBm` RSSI), syncing within `10s`.
  6. **`NFR-06` Data Integrity & Audit:** `0%` double-booking across `100` parallel slot requests, `≥ 7-year` immutable GST audit trails, `≥ 99.9%` legacy migration accuracy.

---

### 2.3 MoSCoW Prioritization (Defense Against Scope Creep)
**Intuition:** You have `₹18,00,000` and `20 weeks`. You cannot build Amazon + Uber + ERP in 20 weeks. **MoSCoW** forces owner and vendor to agree upfront on what is essential vs. optional vs. excluded.

* **M — Must-Have:** Non-negotiable core for launch (`FR-01, FR-02, FR-03, FR-04, FR-06, FR-07, FR-09, FR-10` + `NFR-01, NFR-02, NFR-03, NFR-06`). Without these, QuickFix cannot take bookings, prevent double-booking, or collect money legally.
* **S — Should-Have:** High-value operational commitments (`FR-05` Live ETA, `FR-11` Admin Reconciliation & Migration, `NFR-04` Scalability, `NFR-05` Bilingual/Offline App). Important for full business goals.
* **C — Could-Have:** Nice-to-have enhancements (`FR-08` rich review moderation & technician leaderboards, while retaining core 1–5 star score). **Acts as a schedule shock-absorber:** if Week-10 slippage threatens Week-14 Beta, `C` extras defer cleanly to Week 19 without delaying Beta.
* **W — Won't-Have (in Release 1.0):** Explicitly out of scope (`W-01` Spare-parts e-commerce catalog, `W-02` Annual AMC subscriptions, `W-03` Multi-city expansion outside Nagpur, `W-04` AI chatbot). Protects fixed budget!

---

### 2.4 Requirements Traceability Matrix (RTM)
**Definition:** A cross-reference table mapping every requirement forward to **User Stories → Use Cases → Design Modules/Classes → Test Cases** (and backward from failed tests to affected requirements).

* **Why Examiners Love Asking About RTM:** *"How do you prove to the owner at Week 18 that all 11 requirements were actually designed, built, and tested?"*
* **QuickFix Proof:** In [01-SRS.md](01-SRS.md), all `11 FRs` and `6 NFRs` trace cleanly across all `40` User Stories (`US-01..US-40`), `11` Use Cases (`UC-01..UC-11`), exact classes (`TimeSlot`, `Booking`, `AssignmentEngine`, `Payment`, etc.), and test IDs (`TC-BVA-SL01..07`, `TC-DT-01..09`, `TC-NFR06-RACE100`). **Zero orphaned requirements, zero untested features.**

---

## Module 3: System Design, UML Diagrams & Architecture Principles

### 3.1 The 5 UML Diagrams Explained Simply (With Consistency Rules)

Think of building a house: you need a site map (Use Case), a structural blueprint (Class), a plumbing flow animation (Sequence), a daily routine checklist (Activity), and an appliance switch manual (State Machine). If the blueprint says a room has 1 door and the animation walks through 3 doors, the design is broken! **Cross-diagram consistency** means all 5 diagrams use identical actor, class, and method names.

| UML Diagram | Structural or Behavioral? | What It Shows (Plain English) | Key UML Symbols to Know | QuickFix Example ([02-UML-Design.md](02-UML-Design.md)) |
|---|---|---|---|---|
| **1. Use Case** | Behavioral (Scope) | *Who* uses the system (`Actors`) and *what goals* (`Use Cases`) they achieve. | Stick figures, system boundary box, ovals, solid lines, dashed **`<<include>>`** (mandatory sub-step) vs. **`<<extend>>`** (optional/conditional fallback). | 5 Actors (`Customer`, `Technician`, `Call-Centre Agent`, `Admin`, `Payment Gateway`). `UC-03` `<<include>>`s `UC-02` & `UC-04`; `UC-09` Override `<<extend>>`s `UC-04` `[no auto-match]`. |
| **2. Class Diagram** | **Structural** (Static Blueprint) | Domain entities, typed attributes, method signatures, interfaces, and relationships. | 3-box classes (`Name | Attributes | Methods`), visibility (`+` public, `-` private), multiplicities (`1`, `0..*`, `0..1`), filled diamond (`◆` Composition), dashed hollow arrow (`..|>` Realization). | 8 Domain Classes (`Customer`, `ServiceCategory`, `TimeSlot`, `Booking`, `Technician`, `AssignmentEngine`, `Payment`, `Rating`) + `<<interface>> ISlotReservationPort`. `Booking` composes `Payment` (`1 : 0..1`). |
| **3. Sequence** | Behavioral (Time Order) | Step-by-step chronological messages passed between objects for **one scenario**. | Lifelines (vertical dashed lines), activation bars (rectangles), solid arrow (sync call), open/async arrow, dashed arrow (return), **`alt`** combined fragment box (`if/else`). | *"Book a Service Slot and Assign a Technician"*: `CustomerAppUI` calls `cat.calculateEstimate()`, `slot.acquireSoftLock(300)`, `bkg.createPendingBooking()`, async `eng.assignTechnician()`, then `alt` `[tech accepts 60s]` vs. `[else]` releaseLock + Call-Centre queue. |
| **4. Activity** | Behavioral (Workflow) | End-to-end business flowchart showing parallel paths and organizational ownership. | **Swimlanes** (role columns), initial dot `●`, rounded actions, decision diamonds `◇`, **Fork/Join thick bars** (parallel work), bullseye final `◉`. | 4 Swimlanes; after `Tech Match Accepted? [Yes]`, a **Fork bar** runs *Technician En-Route* and *Stream Live GPS ETA* in parallel, joining before *Verify Start OTP*. |
| **5. State Machine** | Behavioral (Object Lifecycle) | Every legal state **one object** (`ServiceBooking`) can exist in and what events change its state. | Rounded state boxes (`entry / do`), transition syntax `event [guard] / action`, initial `●`, final `◉`. | `Requested` → `SlotLocked` → `Assigned` ↔ `Reassigned` → `TechnicianEnRoute` → `InProgress` → `Completed` → `PaidAndClosed` (plus `Cancelled` paths). |

---

### 3.2 Cohesion vs. Coupling (Pro-Level Architecture)

**Everyday Analogy:**
* **Cohesion (Inside One Module):** Think of a kitchen knife drawer vs. a "junk drawer" stuffed with screwdrivers, spoons, batteries, and socks. A kitchen drawer where every item serves *one clear job* has **High Cohesion**. A junk drawer has **Low Cohesion**.
* **Coupling (Between Two Modules):** Think of two Lego bricks vs. two bricks glued together with superglue. Snap-together Lego bricks have **Loose (Low) Coupling**—you can swap one brick without breaking the other. Superglued bricks have **Tight (High) Coupling**—changing one shatters both.

#### Formal Types (Know These for Viva!)
* **Cohesion Spectrum (Worst → Best):** Coincidental → Logical → Temporal → Procedural → Communicational → Sequential → **Functional Cohesion (Best: single well-defined responsibility)**.
* **Coupling Spectrum (Worst → Best):** Content (one module modifies another's internals — *worst!*) → Common (shared global variables) → Control → Stamp → **Data / Interface Coupling (Best: passing only clean data/contracts)**.

#### How QuickFix Enforces **High Cohesion + Loose Coupling**
If the outsourced agency had written `AssignmentEngine` to run raw SQL updates directly on `Booking` and `TimeSlot` tables:
1. Changing slot lock logic (e.g., PostgreSQL → Redis Redlock) would crash technician assignment.
2. Checkout and dispatch teams could not code in parallel without stepping on each other's database locks.

**QuickFix's Architectural Solution (See Figure 2.2 & Figure 2.3):**
* **Loose Coupling via Dependency Inversion (`ISlotReservationPort`):** `TimeSlot` implements `<<interface>> ISlotReservationPort` (`requestLock`, `confirmSlot`, `releaseSlot`). `AssignmentEngine` depends *only* on that interface and communicates with `Booking` asynchronously (`assignTechnician`), never touching `TimeSlot` or `Booking` internals directly.
* **High Functional Cohesion:**
  * *Booking Module (`Booking`, `TimeSlot`)* owns only slot locks and booking states.
  * *Assignment Module (`AssignmentEngine`, `Technician`)* owns only skill/zone matching and ranking.
  * *Billing Module (`Payment`)* owns only PSP webhooks, GST calculation, and payout splits.

---

## Module 4: Project Planning, Scheduling & Critical Path Method (CPM)

### 4.1 Work Breakdown Structure (WBS)
* **Definition:** A deliverable-oriented hierarchical decomposition of 100% of project scope into smaller, controllable **Work Packages** (the **"100% Rule"**: if it isn't in the WBS, it isn't in the project).
* **QuickFix 3-Level WBS:** Root `0.0 QuickFix Marketplace (₹18,00,000 | 20 Weeks)` splits into **7 Level-1 Phases** (`1.0 Initiation`, `2.0 Requirements`, `3.0 Design`, `4.0 Core Build`, `5.0 QA & UAT`, `6.0 Data Migration`, `7.0 Go-Live & Closure`) and **21 Level-2 Work Packages** (`1.1` through `7.3`).

---

### 4.2 Critical Path Method (CPM) & Network Diagram Math

**Intuition:** Imagine cooking breakfast where toasting bread takes `2 min`, boiling eggs takes `8 min`, and pouring juice takes `1 min`. Even if you pour juice super fast (`0.5 min`), breakfast still takes **`8 min`** because boiling eggs is the bottleneck! That longest zero-slack chain is the **Critical Path**.

#### Exact Formulas (0-Based Continuous Timeline: Week 1 = `[0, 1]`)
* **Forward Pass (Left → Right, finds earliest completion):**
  * $ES(\text{start}) = 0$; for any activity with predecessors $P$: $ES = \max_{p \in P} EF(p)$
  * $EF = ES + \text{Duration}$
* **Backward Pass (Right → Left, from Project Finish $T = 20$):**
  * $LF(\text{end}) = T$; for any activity with successors $S$: $LF = \min_{s \in S} LS(s)$
  * $LS = LF - \text{Duration}$
* **Total Float (Slack):**
  $$\text{Total Float} = LS - ES = LF - EF$$
* **Critical Activity Rule:** Any activity with **`Total Float = 0`** sits on the Critical Path—a `1-week` slip there delays the entire project by `1 week`!

#### Worked QuickFix CPM Table (`11` Activities: `A`–`K`)
| ID | Activity | Pred | Dur | ES | EF | LS | LF | Float | Critical? |
|---|---|---|---|---|---|---|---|---|---|
| **A** | Initiation & Interviews | — | 1w | 0 | 1 | 0 | 1 | **0w** | **YES** |
| **B** | Sheet Audit & SRS (**M1@Wk3**) | A | 2w | 1 | 3 | 1 | 3 | **0w** | **YES** |
| **C** | Arch, DB & UML (**M2@Wk6**) | B | 3w | 3 | 6 | 3 | 6 | **0w** | **YES** |
| **D** | UI/UX Bilingual Prototypes | B | 2w | 3 | 5 | 5 | 7 | `2w` | No |
| **I** | Legacy Data Migration | B | 3w | 3 | 6 | 11 | 14 | `8w` | No |
| **E** | Backend APIs & Engine | C | 5w | 6 | 11 | 6 | 11 | **0w** | **YES** |
| **F** | Customer & Tech Apps | C, D | 6w | 6 | 12 | 7 | 13 | `1w` | No |
| **G** | Admin Panel & PSP | E | 2w | 11 | 13 | 11 | 13 | **0w** | **YES** |
| **H** | E2E QA & Beta (**M3@Wk14**) | F, G | 1w | 13 | 14 | 13 | 14 | **0w** | **YES** |
| **J** | Field UAT (**M4@Wk18**) | H, I | 4w | 14 | 18 | 14 | 18 | **0w** | **YES** |
| **K** | Training & Go-Live (**M5@Wk20**) | J | 2w | 18 | 20 | 18 | 20 | **0w** | **YES** |

* **Verify `D` Backward Pass (Common Student Mistake!):** `D` feeds only `F`, whose `LS = 7`. Therefore $LF(D) = 7$, $LS(D) = 7 - 2 = 5$, and $\text{Float}(D) = 5 - 3 = \mathbf{2\text{ weeks}}$.
* **Verify `F` Float Alert:** Mobile App build `F` has only **`1 week` of float** (`LF=13, EF=12`). If mobile devs slip by 2 weeks, `F` steals critical path status and delays Week-14 Beta!
* **Verify Critical Path:** **`A → B → C → E → G → H → J → K`** $= 1 + 2 + 3 + 5 + 2 + 1 + 4 + 2 = \mathbf{20\text{ weeks}}$.

---

### 4.3 Gantt Charts & Deliverable-Linked Payments (Why Not Effort-Based?)
* **Gantt Chart:** Horizontal bar timeline showing start/end dates, parallel overlaps, schedule float bars, and diamond milestones (`◆` at Weeks `3, 6, 14, 18, 20`).
* **Contractual Governance Principle (*Why Payments Tie to Accepted Deliverables, Not Effort*):**
  1. **Effort-Based Trap:** Paying on *hours worked* rewards slow coding—an agency can burn ₹90,000/week writing unintegrated code while shipping zero working screens.
  2. **Deliverable-Gated Protection:** QuickFix releases only **25% (`₹4,50,000`)** during specification/design (`M1: ₹1.80L`, `M2: ₹2.70L`) and holds **75% (`₹13,50,000`)** behind tested software (`M3 Beta: ₹6.30L`, `M4 UAT: ₹4.50L`, `M5 Go-Live: ₹2.70L`). Every rupee requires written **Owner Sign-Off** against objective acceptance criteria.

---

## Module 5: Project Monitoring, Control & Earned Value Management (EVM)

### 5.1 Activity-Based vs. Outcome-Based Reporting
* **Activity-Based Reporting (Vanity Metric):** *"We finished 70% of coding."* Why it lies: UI buttons exist on developer laptops, but payment webhooks fail, slot locks race, and nothing runs on staging.
* **Outcome-Based Reporting (Binary Definition of Done):** A user story equals **`0%`** until it is coded, merged to staging, QA-verified, and **demonstrated live to the owner** (`100%` accepted). There is no "80% done story."

---

### 5.2 Earned Value Management (EVM) Formulas & Week-10 Audit Math

**Intuition:** Suppose you hire painters to paint `40` rooms for `₹6,30,000` (`₹15,750/room`). By Day 10 you planned `26` rooms painted. They claim *"70% done!"* (`28` rooms). You walk in and count only **`22`** rooms actually finished. EVM turns that walk-through into exact financial truth!

| EVM Term | Formula | QuickFix Week-10 Build-Scope Calculation (`40` Stories = `₹6,30,000`) | Meaning |
|---|---|---|---|
| **Value / Story** | $\frac{\text{M3 Budget}}{40\text{ Stories}}$ | $\frac{₹6,30,000}{40} = \mathbf{₹15,750}$ per accepted story | Monetary worth of 1 accepted story |
| **Planned Value ($PV$)** | $\text{Planned Stories} \times ₹15,750$ | Baseline @ Wk 10 = `26/40 (65.0%)` → $26 \times 15,750 = \mathbf{₹4,09,500}$ *(Total project $PV_{\text{total}} = ₹4,50,000 + ₹4,09,500 = ₹8,59,500$)* | Work that *should* be done by Week 10 |
| **Earned Value ($EV$)** | $\text{Accepted Stories} \times ₹15,750$ | Actual @ Wk 10 = **`22/40 = 55.0%`** → $22 \times 15,750 = \mathbf{₹3,46,500}$ *(Total $EV_{\text{total}} = ₹7,96,500$)* | Real value actually earned & accepted |
| **Reporting Gap** | $\text{Claimed \%} - \text{Actual \%}$ | $70.0\% - 55.0\% = \mathbf{+15.0\%}$ overstatement (`28 - 22 =` **`6 stories behind claim`**) | Exposes phantom vendor progress |
| **Schedule Variance ($SV$)** | $EV - PV$ | $₹3,46,500 - ₹4,09,500 = \mathbf{-₹63,000}$ (`4` stories behind baseline) | Negative = **Behind Schedule** |
| **Schedule Perf. Index ($SPI$)** | $\frac{EV}{PV}$ | $\frac{3,46,500}{4,09,500} = \frac{22}{26} = \mathbf{0.846}$ *(Total project $SPI_{\text{total}} = 0.927$)* | `< 1.0` = burning at only `84.6%` of planned speed! |

**Actionable Week-10 Corrective Plan:**
1. Enforce strict **Binary DoD** at Friday staging demos (`0` credit for unintegrated screens).
2. Raise acceptance burn velocity from `5.5` stories/wk to **`≥ 6.0` stories/wk** in Weeks 11–13 (`18` remaining stories).
3. Put the agency on formal written notice: **`₹6,30,000` (M3)** stays frozen until all Must/Should criteria pass.
4. Keep the **MoSCoW valve** ready (`FR-08` rich extras shifted to Week 19 if `SPI` stays `< 0.90` at Week 12).

---

## Module 6: Software Testing, Quality Assurance & Metrics

### 6.1 Verification vs. Validation & Testing Pyramid
* **Verification (*"Are we building the product right?"*):** Checking artifacts against specifications without necessarily executing live business scenarios—SRS reviews, UML consistency checks, code reviews (`M1`, `M2`).
* **Validation (*"Are we building the right product?"*):** Executing software to verify it solves the customer's real-world Nagpur needs—Beta & Field UAT (`M3`, `M4`).
* **Testing Levels (Pyramid):**
  1. **Unit Testing:** Individual functions (e.g., `calculateEstimate()` rounding).
  2. **Integration Testing:** Two modules talking (e.g., `Booking` → `ISlotReservationPort` → `TimeSlot`, PSP HMAC webhook).
  3. **System / Beta Testing:** Complete staging system tested against all FRs & NFRs (`500` concurrent users load test).
  4. **User Acceptance Testing (UAT):** Real Nagpur customers, call-centre staff, and plumbers running live pilot scenarios before Go-Live.

---

### 6.2 Three Essential Black-Box Test Design Techniques

#### Technique 1: Boundary Value Analysis (BVA)
* **Why It Works:** Developers constantly make off-by-one bugs (`<` vs `<=`, `>` vs `>=`) right at numeric edges! In fact, QuickFix Defect `DEF-03` caught exactly that (`₹25,000` rejected due to `<` instead of `<=`)!
* **Standard 7-Point BVA Formula:** For valid range $[\min, \max]$, always test: **`min-1` (Invalid), `min` (Valid), `min+1` (Valid), `nominal` (Valid), `max-1` (Valid), `max` (Valid), `max+1` (Invalid)**.
* **QuickFix Worked Examples ([05-QA-Test-Plan.md](05-QA-Test-Plan.md)):**
  * **Slot Start Time (`08:00` to `20:00 IST`):** Test `07:59` (Reject), `08:00` (Accept), `08:01` (Accept), `14:00` (Accept), `19:59` (Accept), `20:00` (Accept), `20:01` (Reject).
  * **Service Price (`₹199` to `₹25,000`):** Test `₹198` (Reject), `₹199` (Accept), `₹200` (Accept), `₹1,250` (Accept), `₹24,999` (Accept), `₹25,000` (Accept), `₹25,001` (Reject / escalate to Admin custom quote).

#### Technique 2: Equivalence Class Partitioning (ECP)
* **Why It Works:** Testing `₹205, ₹206, ₹207...` wastes time because they all behave identically. Divide inputs into **valid** and **invalid buckets (partitions)** and pick 1 representative per bucket.
* **QuickFix Examples:**
  * Nagpur PIN: Valid `440001–440037` (sample `440010`) vs. Invalid outside city (sample `400001` Mumbai).
  * Rating Score: Valid integer `1..5` on `PaidAndClosed` (`4`) vs. Invalid `<1 / >5 / decimal` (`0`, `6`, `4.5`) vs. Invalid booking state (`5` on `Cancelled`).

#### Technique 3: Decision Tables
* **Why It Works:** When multiple boolean conditions interact (`Slot Open?`, `Exact Skill/Zone?`, `Tech ONLINE?`, `Call-Centre Override?`), prose becomes confusing and programmers miss edge combinations.
* **QuickFix Proof:** `4` binary conditions produce $2^4 = \mathbf{16}$ theoretical combinations, systematically collapsed into **9 deterministic rules (`R1–R9`)** using "don't-care" dashes (`—`) so every rule sums back to $1+1+1+1+2+2+4+2+2 = 16/16$ combinations covered (`DT-01`..`DT-09`)! For example, `R5` (`Slot Open=Y`, `Skill/Zone=N`, `Override=N`) guarantees a carpenter is never dispatched to fix a leaking pipe.

---

### 6.3 QA Metrics With Worked QuickFix Calculations

1. **Defect Density (Measures code quality normalized by software size):**
   $$\text{Defect Density} = \frac{\text{Total Logged Defects}}{\text{System Size (KLOC or FP)}}$$
   * **QuickFix Math:** `20` total defects across `16.0 KLOC` (`16,000` lines of code, or `320 Function Points`):
     $$\text{Defect Density} = \frac{20}{16.0\text{ KLOC}} = \mathbf{1.25\text{ defects / KLOC}} \quad \left(\text{or } \frac{20}{320\text{ FP}} = \mathbf{0.0625\text{ defects / FP}}\right)$$

2. **Defect Removal Efficiency — DRE (Measures how effective our QA team was at catching bugs *before* customers/UAT saw them):**
   $$\text{DRE} = \frac{\text{Defects Removed Before Release}}{\text{Defects Removed Before Release} + \text{Defects Found in UAT/Production}} \times 100$$
   * **QuickFix Math:** `18` defects caught and removed during Sprint/Integration/Beta QA (`DEF-01..DEF-18`), and `2` defects found during UAT (`DEF-19`, `DEF-20`):
     $$\text{DRE} = \frac{18}{18 + 2} \times 100 = \frac{18}{20} \times 100 = \mathbf{90.00\%}$$
   * **Interpretation:** `DRE = 90.00%` with `0` Open Critical/High bugs meets the Milestone 4 UAT quality gate (industry average for outsourced apps is ~80–85%), while closing `DEF-19` and `DEF-20` in Week 19 achieves full Go-Live readiness.

---

## Module 7: Risk Management (RMMM) & Project Closure

### 7.1 Risk vs. Issue (The Most Important Governance Distinction!)
| Dimension | **Risk** | **Issue** |
|---|---|---|
| **Time Horizon** | **Future uncertainty** ($0 < P < 1$ — *"might happen"*). | **Present reality** ($P = 1.0$ — *"already happened"*). |
| **Management Tool** | **Risk Register + RMMM Plan** (proactive buffers, contracts). | **Active Issue Log** (immediate owner, emergency triage, due date). |
| **QuickFix Examples** | `R-01` Techs refuse app ($0.5$), `R-02` Agency misses Beta ($0.4$), `R-03` Pricing disputes ($0.3$), `R-04` Recon errors ($0.2$). | `ISS-01` Week-10 `15%` shortfall, `ISS-02` Dirty legacy Excel (`14%` dupes), `ISS-03` `9/35` missing tech KYC, `ISS-04` Delayed PSP sandbox keys. |

### 7.2 Risk Exposure Ranking (`E = P × I`)
| Rank | Risk ID | Risk Description | Prob ($P$) | Impact ($I$) | Exposure ($E = P \times I$) | Strategy & Contractual Defense |
|---|---|---|---|---|---|---|
| **1** | **R-01** | Technicians refuse to use app | `0.5` | `7` | **`3.5`** | **Mitigate:** Marathi/Hindi ≤3-tap UI (`NFR-05`), offline sync, field training gated in M5 (`₹2.7L`). |
| **2** | **R-02** | Agency misses Week-14 Beta | `0.4` | `8` | **`3.2`** | **Mitigate / Transfer:** 100% M3 `₹6.30L` holdback, `0.5%/wk` SLA penalty, Git source escrow. |
| **3** | **R-03** | Pricing disputes | `0.3` | `5` | **`1.5`** | **Mitigate / Avoid:** Locked `ServiceCategory` rate card, `₹199–₹25K` cap, customer approval for parts. |
| **4** | **R-04** | Payment reconciliation errors | `0.2` | `7` | **`1.4`** | **Mitigate / Transfer:** Nightly automated PSP reconciliation (`> ₹0.01` alert) + 30-day warranty. |

### 7.3 Anatomy of an **RMMM Plan** (Top 3 Risks Only)
Every serious risk gets a three-part RMMM sheet ([06-Risk-Register.md](06-Risk-Register.md)):
1. **Mitigation (Before it happens):** Actions that lower $P$ or $I$ upfront (e.g., recruiting 5 senior Nagpur plumbers in Week 5 as app champions lowers `R-01`).
2. **Monitoring (Early Warning Triggers):** Quantitative indicators watched weekly (e.g., `SPI_build < 0.90` triggers `R-02` escalation; app usage `< 80%` triggers `R-01` clinic).
3. **Management / Contingency (If it happens anyway):** Pre-funded fallback response (e.g., 60-day `₹25/job` tech compliance bonus + Call-Centre override bridge; freezing `₹6.30L` M3 check + MoSCoW scope valve).

### 7.4 Project Closure & IP Handover (`M5` — Week 20)
Never pay the final **`₹2,70,000` (15%)** until the owner receives: (1) full Git repositories and cloud root credentials (prevents vendor lock-in!), (2) `≥ 99.9%` migrated Nagpur records, (3) trained call-centre & technician cohorts, and (4) a signed 30-day post-Go-Live defect warranty.

---

## Module 8: Top 25 SEPM Viva-Voce Questions & Model Answers

### Part A: General SEPM Concepts & Governance (Q1–Q10)

**Q1. What is the difference between a software engineer and a programmer?**  
> **Model Answer:** A programmer writes code to make one module run, whereas a software engineer applies a disciplined lifecycle—eliciting measurable requirements, designing loosely coupled architecture, estimating schedules via WBS/CPM, tracking outcomes via EVM, verifying via systematic QA metrics, and mitigating vendor and operational risks.

**Q2. Why did you recommend a Hybrid Milestone-Gated Agile model instead of pure Waterfall or pure Scrum?**  
> **Model Answer:** Pure Waterfall hides integration failures until late in the cycle, whereas pure Scrum without contractual gates leaves a non-technical owner exposed on a ₹18 lakh fixed quote. Our hybrid model locks fixed deliverable gates (`M1–M5`) for payments while running weekly staging story demos (`40` user stories) so progress is verified continuously.

**Q3. Why is *"The system shall be fast and secure"* rejected in an IEEE 830 SRS?**  
> **Model Answer:** Because adjectives like "fast" and "secure" are untestable—the agency and owner will argue endlessly over whether `5 seconds` is "fast." Instead, our SRS mandates quantitative targets such as `p95 ≤ 1.5s` under `500` concurrent users (`NFR-02`) and `0` raw cards stored with `TLS 1.3`, `AES-256`, and HMAC webhook checks (`NFR-03`).

**Q4. Explain MoSCoW prioritization and how it protects QuickFix's ₹18 lakh budget.**  
> **Model Answer:** MoSCoW classifies items into Must-Have, Should-Have, Could-Have, and Won't-Have. By putting non-essential ideas like spare-parts e-commerce and multi-city support in **Won't-Have (`W-01..W-04`)**, we stop scope creep; by classifying rich review leaderboards as **Could-Have (`FR-08`)**, we preserve a schedule relief valve if Week-14 Beta faces slippage.

**Q5. What is an RTM and how does an owner use it?**  
> **Model Answer:** A Requirements Traceability Matrix links every requirement (`FR-01..11`, `NFR-01..06`) to its User Stories, Use Case, Design Class, and Test Case ID. It guarantees two things: zero requirements are forgotten during build, and zero unauthorized "gold-plated" features slip in without test verification.

**Q6. Explain `<<include>>` vs. `<<extend>>` in a UML Use Case Diagram with QuickFix examples.**  
> **Model Answer:** `<<include>>` represents a mandatory shared sub-step—every time a customer locks a slot (`UC-03`), price estimation (`UC-02`) and auto-assignment (`UC-04`) must execute. `<<extend>>` represents optional or conditional fallback behavior—Call-Centre Manual Override (`UC-09`) extends `UC-04` only when `[no auto-match]` occurs.

**Q7. What is the difference between Verification and Validation?**  
> **Model Answer:** Verification asks *"Are we building the product right?"* by reviewing specifications and design consistency (`M1` SRS, `M2` UML reviews). Validation asks *"Are we building the right product?"* by running live software during Beta and Nagpur pilot UAT (`M3`, `M4`) to confirm real business problems are solved.

**Q8. Why should software payments tie to accepted deliverables rather than effort/hours worked?**  
> **Model Answer:** Effort-based billing transfers vendor inefficiency onto the owner—you pay even if code isn't integrated or tested. Tying QuickFix's `₹18,00,000` across five deliverable-gated sign-offs holds `75% (₹13,50,000)` behind working staging/UAT/live software, forcing quality before cash release.

**Q9. What is the difference between a Risk and an Issue?**  
> **Model Answer:** A Risk is a probabilistic future event ($0 < P < 1$) managed proactively through mitigation and contingency contracts (e.g., *technicians might refuse the app*, $P=0.5$). An Issue has already occurred ($P = 1.0$) and requires immediate corrective action in a separate Issue Log (e.g., *Week-10's 15% shortfall* `ISS-01` or *9 missing KYC packets* `ISS-03`).

**Q10. What is the difference between `Defect Density` and `Defect Removal Efficiency (DRE)`?**  
> **Model Answer:** Defect Density measures total defects normalized by software size ($\text{Defects} / \text{KLOC}$) to gauge code quality, whereas DRE measures the QA team's effectiveness at catching bugs *before* release ($\frac{\text{Pre-Release Fixed}}{\text{Total Defects}} \times 100$).

---

### Part B: QuickFix Case Study No. 62 Defense (Q11–Q25)

**Q11. How did you keep `Booking` and `Technician Assignment` loosely coupled and highly cohesive?**  
> **Model Answer:** `AssignmentEngine` never queries or locks `TimeSlot` or `Booking` tables directly. Instead, `TimeSlot` implements an abstract interface `ISlotReservationPort` (`requestLock`, `confirmSlot`, `releaseSlot`), and `Booking` dispatches `assignTechnician` asynchronously. Each module holds one cohesive job, allowing parallel vendor work without database lock collisions.

**Q12. Trace what happens in your Sequence Diagram if no technician accepts within 60 seconds.**  
> **Model Answer:** Inside the `alt [else]` branch, `AssignmentEngine` calls `slot.releaseLock()` so capacity isn't stranded, calls `bkg.updateState(PENDING_MANUAL_DISPATCH, sys)`, and pushes the request to the Nagpur Call-Centre queue (`queuedForCallCentre`) so an operator can manually assign a technician (`FR-09`).

**Q13. Why does your State Machine Diagram require a `Start OTP` transition between `TechnicianEnRoute` and `InProgress`?**  
> **Model Answer:** Without `verifyStartOTP()`, technicians could falsely mark jobs started or completed remotely, causing billing and arrival disputes. The 4-digit customer OTP proves physical presence on-site and automatically stops battery-draining GPS tracking (`FR-05`, `FR-06`).

**Q14. Why did you keep `FR-09` (Call-Centre Manual Override) if the owner is building mobile apps?**  
> **Model Answer:** Because Nagpur households still have elderly or non-app callers, and automated technician pools occasionally run dry in specific wards. `FR-09` feeds phone orders into the exact same atomic `TimeSlot` pool so call-centre revenue continues with zero spreadsheet double-bookings.

**Q15. Walk through your Critical Path calculation. Which tasks have zero float, and which non-critical task is riskiest?**  
> **Model Answer:** Using 0-based continuous weeks, Forward and Backward passes yield the Critical Path **`A → B → C → E → G → H → J → K` = `20 weeks`** (`0w` float). Among non-critical tasks (`D = 2w`, `F = 1w`, `I = 8w`), Mobile App build **`F`** is the riskiest because it has only **`1 week` of float**—a 2-week mobile slip immediately delays Week-14 Beta.

**Q16. Why does Legacy Data Migration (`Activity I`) have `8 weeks` of float, and what does that allow?**  
> **Model Answer:** `I` depends on Requirements (`B`, `EF=3`) and only gates UAT (`J`, `LS=14`), giving $14 - 6 = 8$ weeks of float (`LF=14, EF=6`). This lets the Nagpur call-centre team clean duplicate phones and finish missing technician KYC (`ISS-03`) in parallel without delaying software developers.

**Q17. At Week 10, the agency claims "70% complete" while 22/40 stories are accepted. Show the exact math and explain why it matters.**  
> **Model Answer:** Outcome completion is $\frac{22}{40} \times 100 = \mathbf{55.0\%}$. Compared against the `70.0%` (`28` equiv.) claim, there is a **`15.0%` overstatement (`6` user stories behind claim)**. Against our `26`-story (`65.0%`) baseline, `PV_build = ₹4,09,500`, `EV_build = ₹3,46,500`, `SV = -₹63,000`, and `SPI_build = 0.846`—exposing an active schedule threat to Week-14 Beta (`Risk R-02`).

**Q18. What exact contractual actions do you take at Week 10 before Week 14 Beta?**  
> **Model Answer:** Four immediate controls: (1) enforce Binary Definition of Done at Friday staging demos, (2) require `≥ 6.0` accepted stories/week across Weeks 11–13, (3) hold `₹6,30,000` (M3) 100% until Must/Should criteria and load/security tests pass, and (4) prepare the MoSCoW valve on `FR-08` rich extras if `SPI < 0.90` persists at Week 12.

**Q19. Show your Boundary Value Analysis (BVA) test cases for Slot Time (`08:00–20:00`) and Service Price (`₹199–₹25,000`).**  
> **Model Answer:** Using 7-point BVA (`min-1, min, min+1, nominal, max-1, max, max+1`): Slot Time tests `07:59` (Reject), `08:00`, `08:01`, `14:00`, `19:59`, `20:00` (Accept), and `20:01` (Reject). Price tests `₹198` (Reject), `₹199`, `₹200`, `₹1,250`, `₹24,999`, `₹25,000` (Accept), and `₹25,001` (Reject / escalate to Admin quote). This catches `<` vs `<=` defects like `DEF-03`.

**Q20. How did you verify all combinations in your Slot Availability & Skill Matching Decision Table?**  
> **Model Answer:** Four binary conditions (`Slot Capacity > 0`, `Skill & Zone Match`, `Tech ONLINE`, `Call-Centre Override`) create $2^4 = 16$ theoretical combinations. Using don't-care (`—`) reduction, we collapsed them cleanly into `9` rules (`R1–R9`) whose combination counts sum back to $1+1+1+1+2+2+4+2+2 = 16$, mapping one test case (`DT-01..DT-09`) to every rule.

**Q21. Show your Defect Density and DRE calculations from the simulated defect log.**  
> **Model Answer:** Over our `16.0 KLOC` (`320 FP`) baseline, QA logged `20` defects (`18` caught pre-UAT, `2` caught in UAT). **Defect Density** $= \frac{20}{16.0} = \mathbf{1.25\text{ defects/KLOC}}$ (`0.0625 defects/FP`). **DRE** $= \frac{18}{18 + 2} \times 100 = \mathbf{90.00\%}$, meeting our UAT exit threshold with `0` open Critical/High bugs.

**Q22. Rank QuickFix's 4 risks by Exposure and explain why `R-01` ranks #1 even though `R-02` has higher Impact.**  
> **Model Answer:** Risk Exposure is $E = P \times I$: **`R-01`** Techs refuse app ($0.5 \times 7 = \mathbf{3.5}$) > **`R-02`** Misses Beta ($0.4 \times 8 = \mathbf{3.2}$) > **`R-03`** Pricing disputes ($0.3 \times 5 = \mathbf{1.5}$) > **`R-04`** Payment recon errors ($0.2 \times 7 = \mathbf{1.4}$). Even though Beta delay has higher Impact (`8` vs `7`), technician app refusal has a `50%` probability, giving it the highest expected exposure (`3.5`).

**Q23. How does your RMMM plan mitigate `R-01` (Technicians refuse app) both technically and operationally?**  
> **Model Answer:** Technically, `NFR-05` enforces Marathi/Hindi/English labels, `≤ 3 taps` per state, and a local SQLite offline queue syncing within `10s` after basement signal drops. Operationally, we recruit 5 senior Nagpur plumbers/electricians as zone champions, tie two on-site trainings to M5 payment, and run a 60-day `₹25/job` digital bonus if adoption dips below `80%`.

**Q24. What contractual protections exist inside `R-02` if the agency still slips past Week 14?**  
> **Model Answer:** The owner retains **`₹6,30,000` (M3)** plus **`₹7,20,000` (M4 + M5)**—total **`₹13.50L` (75% leverage)**—enforces a `0.5%/week` SLA delay penalty (capped at 5%), and uses daily commits in an owner-controlled escrow Git repository so a replacement team can step in if slip exceeds 3 weeks.

**Q25. What are the 3 most important things the Nagpur owner must verify before signing the final ₹2,70,000 Go-Live check (`M5`)?**  
> **Model Answer:** (1) Full **Git source code, secrets, and cloud root IP transfer** so the agency can never hold the platform hostage; (2) **0 open Critical/High/Medium bugs** with `≥ 99.9%` legacy Nagpur data cutover verified; and (3) signed **30-day post-Go-Live defect warranty** plus completed training of all call-centre staff and active technicians.
