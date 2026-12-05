# Deliverable 3: Project Plan, Scheduling & Milestone Governance

**Project:** QuickFix — Home Services Booking Marketplace (Case Study No. 62)  
**Contract Baseline:** ₹18,00,000 Fixed-Price | 20 Weeks (5 Deliverable-Gated Milestones)  
**Prepared By:** Prince Singh (Roll No. `150096725168`)  

---

## 1. Work Breakdown Structure (3-Level WBS)

To establish measurable control over the outsourced agency's 20-week quote, project scope is decomposed into **7 Level-1 phases** and **21 Level-2 deliverable work packages**. Every Level-2 package feeds into an objective Milestone Sign-Off Gate (`M1`–`M5`).

![3-Level Work Breakdown Structure](../diagrams/06_wbs_diagram.png)

| WBS Code | Phase / Work Package | Deliverable Output | Target Window | Gate |
|---|---|---|---|---|
| **1.0** | **Project Initiation & Governance** | Charter, Stakeholder Matrix, Vendor Governance Protocol | Week 1 | Kickoff |
| 1.1–1.3 | Charter, Stakeholder Mapping, Governance Setup | Signed governance SLA & sprint demo cadence | Week 1 | — |
| **2.0** | **Requirements Engineering** | Validated IEEE 830 SRS & RTM | Weeks 2–3 | **M1** |
| 2.1–2.3 | Nagpur Interviews, Legacy Sheet Audit, IEEE 830 SRS | Elicitation report, 11 FRs, 6 measurable NFRs, MoSCoW, RTM | Weeks 2–3 | **M1 (Wk 3)** |
| **3.0** | **System Design & Architecture** | Complete UML Package, DB Schema, API Spec & Prototypes | Weeks 4–6 | **M2** |
| 3.1–3.3 | DB/API Contract, 5 Consistent UML Diagrams, Bilingual UI/UX | Signed M2 Design Pack + clickable Marathi/Hindi/EN Figma | Weeks 4–6 | **M2 (Wk 6)** |
| **4.0** | **Core Platform Build (40 User Stories)** | Integrated Backend, Customer App, Tech App & Admin Panel | Weeks 7–13 | Pre-M3 |
| 4.1 | Backend APIs, Pricing, Slot Lock & Assignment Engine | Deployed staging microservices + unit tests | Weeks 7–11 | — |
| 4.2–4.3 | Customer Mobile App & Technician Field App | Android/iOS builds with offline SQLite & live GPS | Weeks 7–12 | — |
| 4.4 | Admin Panel, Call-Centre Override & PSP Integration | Web ops panel + Razorpay/UPI sandbox webhooks | Weeks 12–13 | — |
| **5.0** | **Quality Assurance, Beta & UAT** | Automated Regression, Beta Build & Signed UAT Evidence | Weeks 14–18 | **M3 / M4** |
| 5.1–5.2 | E2E QA Regression & Beta Release Deployment | Staging Beta build + k6 load/OWASP security test logs | Week 14 | **M3 (Wk 14)** |
| 5.3 | Controlled Nagpur Field UAT & Defect Closure | 0 Sev-1/Sev-2 open bugs + owner UAT sign-off | Weeks 15–18 | **M4 (Wk 18)** |
| **6.0** | **Legacy Data Cleansing & Migration** | Deduplicated Customers, Verified Rate Cards & Tech KYC | Weeks 4–6 (Float 8w) | Pre-M4 |
| 6.1–6.3 | Sheet Cleansing, Tech KYC Ingestion, Dry-Run Verify | ≥ 99.9% record reconciliation validation report | Weeks 4–6 | — |
| **7.0** | **Go-Live, Training & Project Closure** | Production Launch, Field Adoption & Closure Handover | Weeks 19–20 | **M5** |
| 7.1–7.3 | Marathi/Hindi Tech Training, Production Cutover, Closure | Live store release, source/IP transfer, 30-day warranty | Weeks 19–20 | **M5 (Wk 20)** |

---

## 2. Network Diagram (AON) & Critical Path Analysis

*(Timeline convention: 0-based continuous project weeks where Week 1 spans `[0, 1]` and Milestone `M1` occurs at end of Week 3 `EF = 3`, ..., `M5` at `EF = 20`.)*

![AON Network Diagram & Critical Path](../diagrams/07_network_critical_path.png)

### Forward Pass, Backward Pass & Float Table
| Act ID | Activity Description | Predecessors | Dur (Wks) | ES | EF | LS | LF | Total Float (`LS - ES`) | Critical? |
|---|---|---|---|---|---|---|---|---|---|
| **A** | Initiation, Charter & Stakeholder Interviews | — | **1** | 0 | 1 | 0 | 1 | **0w** | **YES** |
| **B** | Legacy Sheet Audit & IEEE 830 SRS (**M1 @ Wk 3**) | A | **2** | 1 | 3 | 1 | 3 | **0w** | **YES** |
| **C** | System Architecture, DB & 5 UML Diagrams (**M2 @ Wk 6**) | B | **3** | 3 | 6 | 3 | 6 | **0w** | **YES** |
| **D** | UI/UX Wireframes & Bilingual Prototypes | B | **2** | 3 | 5 | 5 | 7 | **2w** | No |
| **I** | Legacy Nagpur Spreadsheet Cleansing & Migration Dry-Run | B | **3** | 3 | 6 | 11 | 14 | **8w** | No |
| **E** | Core Backend APIs, Pricing, Slot Lock & Assignment Engine | C | **5** | 6 | 11 | 6 | 11 | **0w** | **YES** |
| **F** | Customer App & Technician App Mobile Build | C, D | **6** | 6 | 12 | 7 | 13 | **1w** | No |
| **G** | Admin Panel, Call-Centre Override & PSP Integration | E | **2** | 11 | 13 | 11 | 13 | **0w** | **YES** |
| **H** | E2E Integration, QA Regression & Beta Release (**M3 @ Wk 14**) | F, G | **1** | 13 | 14 | 13 | 14 | **0w** | **YES** |
| **J** | Field UAT Execution & Defect Closure (**M4 @ Wk 18**) | H, I | **4** | 14 | 18 | 14 | 18 | **0w** | **YES** |
| **K** | Technician Field Training, Cutover & Go-Live (**M5 @ Wk 20**) | J | **2** | 18 | 20 | 18 | 20 | **0w** | **YES** |

### Critical Path Verification
* **Critical Path:** **`A → B → C → E → G → H → J → K`**
* **Total Project Duration:** $1 + 2 + 3 + 5 + 2 + 1 + 4 + 2 = \mathbf{20\text{ weeks}}$.
* **Management Insight on Float:**
  * Activity **`F` (Mobile Apps)** has only **1 week of float** (`LF=13, EF=12`), meaning any mobile delay beyond 1 week instantly becomes critical and blocks Week-14 Beta (`Risk R-02`).
  * Activity **`I` (Legacy Spreadsheet Migration)** carries **8 weeks of float** (`LF=14`), allowing the owner's call-centre team to cleanse dirty customer/KYC records across Weeks 4–13 without blocking software development—provided it completes strictly before Week-14 UAT entry.

---

## 3. 20-Week Gantt Chart & Milestone Chart

![20-Week Gantt Chart & Milestones](../diagrams/08_gantt_milestone_chart.png)

---

## 4. Resource Allocation Plan (Weeks 1–20)

| Role | Allocation Focus | W1–3 (Req) | W4–6 (Design) | W7–14 (Build/Beta) | W15–18 (UAT) | W19–20 (Go-Live) |
|---|---|---|---|---|---|---|
| **IT Project Manager (Owner Rep)** | Milestone audits, EVM/burn-up, risk & contract control | 1.0 FTE | 0.5 FTE | 0.5 FTE | 1.0 FTE | 1.0 FTE |
| **Business Analyst (BA)** | Field interviews, sheet analysis, SRS, UAT scripts | 1.0 FTE | 0.5 FTE | 0.25 FTE | 0.75 FTE | 0.25 FTE |
| **UI/UX Designer** | Bilingual Marathi/Hindi/EN wireframes & usability fix | 0.25 FTE | 1.0 FTE | 0.25 FTE | 0.25 FTE | — |
| **Backend Developers (×2)** | Pricing, slot lock, `AssignmentEngine`, PSP webhooks | — | 0.5 FTE | 2.0 FTE | 1.0 FTE | 0.5 FTE |
| **Mobile Developers (×2)** | React Native Customer & Technician Apps + SQLite sync | — | 0.25 FTE | 2.0 FTE | 1.0 FTE | 0.5 FTE |
| **Web / Admin Frontend Dev (×1)** | Admin Reconciliation Panel & Call-Centre Override UI | — | — | 1.0 FTE | 0.5 FTE | 0.25 FTE |
| **QA & Automation Engineer (×1)** | BVA/ECP/Decision Table tests, k6 load, defect triage | 0.25 FTE | 0.25 FTE | 1.0 FTE | 1.0 FTE | 0.5 FTE |
| **DevOps / Data Migration Eng (×1)** | CI/CD, TLS/AES security, legacy CSV/Excel ETL | — | 0.5 FTE | 0.5 FTE | 0.5 FTE | 1.0 FTE |

---

## 5. Contractual Milestone-Payment Schedule & Governance Justification

### 5.1 Exact Payment Schedule (`Total = ₹18,00,000`)
| Milestone | Target Week | Deliverable Gate | Payment % | Exact Payout (₹) | Cumulative Payout (₹) | Mandatory Owner Acceptance Evidence ("What to Sign") |
|---|---|---|---|---|---|---|
| **M1** | **Week 3** | Requirements Sign-off | **10%** | **₹1,80,000** | ₹1,80,000 (10%) | Signed IEEE 830 SRS (`11 FRs`, `6 measurable NFRs`, MoSCoW, RTM) + Legacy Sheet Audit Report |
| **M2** | **Week 6** | Design Sign-off | **15%** | **₹2,70,000** | ₹4,50,000 (25%) | Consistent 5-Diagram UML Package + DB Schema/ERD + OpenAPI Spec + Bilingual Figma Sign-off |
| **M3** | **Week 14** | Beta Release | **35%** | **₹6,30,000** | ₹10,80,000 (60%) | **40/40 user stories accepted** on staging APK/Web + PSP sandbox test + `p95 ≤ 1.5s` load report + 0 Sev-1 defects |
| **M4** | **Week 18** | UAT Complete | **25%** | **₹4,50,000** | ₹15,30,000 (85%) | Live Nagpur pilot UAT sign-off + Legacy Data Migration ≥99.9% verified + **DRE ≥ 90%**, 0 Open Sev-1/Sev-2 bugs |
| **M5** | **Week 20** | Go-Live | **15%** | **₹2,70,000** | **₹18,00,000 (100%)** | Production Play Store/Web cutover, Git source code & cloud admin handover, tech training complete, warranty active |
| **Total** | **20 Weeks** | — | **100%** | **₹18,00,000** | **₹18,00,000** | — |

### 5.2 Formal Governance Justification: Why Payments Are Linked to Accepted Deliverables, Not Effort

> **Proper Justification for a Non-Technical Owner:**

1. **Eliminates Effort-Padding & "Busyness Illusion":** Under an effort-based (time-and-materials or hours-logged) arrangement, the owner pays ₹90,000/week simply because agency engineers sat at desks writing code—even if zero features are integrated, tested, or usable. Tying every rupee to **owner-accepted deliverables** aligns agency cashflow exclusively with working, verified outcomes.
2. **Protects Against Premature Cash Outflow Before Integration (The M3 35% Gate):** Notice that only **25% (`₹4,50,000`)** is disbursed prior to Week 14, while **75% (`₹13,50,000`)** is gated behind working, testable software (`M3 Beta 35%`, `M4 UAT 25%`, `M5 Go-Live 15%`). If the agency delays Beta or ships buggy code, the owner retains ₹13.5 lakh in leverage—far exceeding the cost of onboarding a replacement vendor if termination becomes necessary.
3. **Prevents "90% Done Forever" Syndrome:** By defining binary **Definition of Done (DoD)** criteria for every milestone (e.g., M3 requires automated tests passing and live demo acceptance of user stories, not *"coding 70% done"*), the owner never has to guess whether the project is truly on track.
4. **Enforces Legal IP & Handover Protection (M5 15% Holdback):** Holding the final ₹2,70,000 (`15%`) until full Git repository transfer, cloud infrastructure root credentials, and Nagpur technician field training are signed guarantees the agency cannot vanish post-launch leaving the owner locked out of source code.
