# QuickFix — Home Services Booking Marketplace (SEPM Case Study No. 62)

[![Report Format](https://img.shields.io/badge/PDF_Report-Navy_Blue_Academic-0F2C59?style=flat-square)](QuickFix_SEPM_CaseStudy62_PrinceSingh.pdf)
[![Course](https://img.shields.io/badge/SEPM-B.Tech_CSE_2025--29_Sem_III-1E3A8A?style=flat-square)](docs/01-SRS.md)
[![University](https://img.shields.io/badge/ITM_Skills_University-Navi_Mumbai-2563EB?style=flat-square)](docs/03-Project-Plan.md)

**Student:** Prince Singh | **Roll Number:** `150096725168` | **GitHub:** [`@PRINCE7021`](https://github.com/PRINCE7021)  
**Subject:** Software Engineering & Project Management (B.Tech CSE 2025–29, Semester III)  
**Institution:** School of Future Tech, ITM Skills University, Kharghar, Navi Mumbai  

---

## Problem Statement & Governance Context

A **Nagpur-based home services company** operates a manual call centre dispatching **plumbers, electricians, and carpenters** to residential households. Calls are logged in unshared spreadsheets, technicians are assigned ad-hoc via phone calls, and customers have zero arrival visibility.

The owner plans to launch three integrated software surfaces (**Customer App**, **Technician App**, and **Admin Panel** supporting booking, slot selection, transparent pricing, digital payments, and ratings) via an outsourced software agency quoting **₹18,00,000 (₹18 Lakh)** and **20 Weeks**. Having never managed a software engagement, the owner requires a rigorous **Software Engineering & Project Management governance framework** detailing how to track real progress, what artifacts to inspect before signing, and what acceptance gates must pass before releasing each payment.

---

## Executive Summary of Mandatory Baseline Figures

### 1. Deliverable-Gated Milestone & Payment Schedule (`₹18,00,000` | `20 Weeks`)
| Milestone | Target Week | Deliverable Gate | Payment % | Payout Amount (₹) | Cumulative Payout |
|---|---|---|---|---|---|
| **M1** | Week 3 | Requirements Sign-off (IEEE 830 SRS + RTM) | 10% | **₹1,80,000** | ₹1,80,000 (10%) |
| **M2** | Week 6 | Design Sign-off (5 UML Diagrams + DB/API + UI/UX) | 15% | **₹2,70,000** | ₹4,50,000 (25%) |
| **M3** | Week 14 | Beta Release (40/40 Stories + Staging Load/Sec) | 35% | **₹6,30,000** | ₹10,80,000 (60%) |
| **M4** | Week 18 | UAT Complete (Nagpur Pilot + ≥99.9% Migration + DRE) | 25% | **₹4,50,000** | ₹15,30,000 (85%) |
| **M5** | Week 20 | Go-Live (Production Cutover + IP Handover + Training) | 15% | **₹2,70,000** | **₹18,00,000 (100%)** |

### 2. Week-10 Outcome-Based Progress Audit
* **Agency Claimed Status (Activity-Based):** `"Development 70% complete"` (`28` story equivalents)
* **Actual Accepted Status (Outcome-Based):** **`22 of 40 user stories accepted = 55.0%`** (`EV_build = ₹3,46,500` vs. `PV_build = ₹4,09,500`, `SPI_build = 0.846`)
* **Reporting Gap / Overstatement:** **`15.0%` overstatement (`6 user stories behind claim`)**

### 3. Exposure-Ranked Risk Register ($E = P \times I$)
| Rank | Risk ID | Risk Description | Prob ($P$) | Impact ($I$) | Exposure ($P \times I$) | Top-3 RMMM? |
|---|---|---|---|---|---|---|
| **1** | **R-01** | Technicians refuse to use app | 0.5 | 7 | **3.5** | **Yes** |
| **2** | **R-02** | Agency misses Week-14 Beta release | 0.4 | 8 | **3.2** | **Yes** |
| **3** | **R-03** | Pricing disputes (estimate vs. final repair bill) | 0.3 | 5 | **1.5** | **Yes** |
| **4** | **R-04** | Payment reconciliation errors | 0.2 | 7 | **1.4** | Register + SLA |

---

## Repository Structure & Deliverables

```text
quickfix-sepm-case-study/
├── QuickFix_SEPM_CaseStudy62_PrinceSingh.pdf   # Consolidated Navy Blue & White PDF report
├── README.md                                   # Portfolio overview & executive dashboard
├── docs/
│   ├── 01-SRS.md                               # IEEE 830 SRS, 11 FRs, 6 quantitative NFRs, MoSCoW, RTM
│   ├── 02-UML-Design.md                        # 5 consistent UML specs + cohesion & coupling justification
│   ├── 03-Project-Plan.md                      # 3-level WBS, AON Critical Path (20w), Gantt & payments
│   ├── 04-Week10-Status.md                     # Outcome vs. activity audit, EVM & M3 recovery controls
│   ├── 05-QA-Test-Plan.md                      # BVA, ECP, Decision Table, 20-defect log, Density & DRE
│   ├── 06-Risk-Register.md                     # P×I Matrix, Issue Log, Top-3 RMMM, Closure & Lessons
│   └── SEPM_Zero_to_Pro_Guide.md               # Complete Zero-to-Pro study handbook + Top 25 Viva Q&A
└── diagrams/                                   # 10 Navy Blue & White 400-DPI PNG + vector SVG diagrams
    ├── 01_use_case_diagram.{png,svg}
    ├── 02_class_diagram.{png,svg}
    ├── 03_sequence_diagram.{png,svg}
    ├── 04_activity_diagram.{png,svg}
    ├── 05_state_machine_diagram.{png,svg}
    ├── 06_wbs_diagram.{png,svg}
    ├── 07_network_critical_path.{png,svg}
    ├── 08_gantt_milestone_chart.{png,svg}
    ├── 09_week10_burnup_variance.{png,svg}
    └── 10_risk_pi_matrix.{png,svg}
```

---

## Visual Architecture & Governance Previews

### UML Domain Model & Service Sequence (`Deliverable 2`)
| Class Diagram (Loose Coupling via `ISlotReservationPort`) | Sequence Diagram (`Book Slot & Assign Technician`) |
|---|---|
| ![Class Diagram](diagrams/02_class_diagram.png) | ![Sequence Diagram](diagrams/03_sequence_diagram.png) |

### 20-Week Schedule, Week-10 Burn-Up & Risk Exposure (`Deliverables 3, 4 & 6`)
| 20-Week Gantt & Milestone Chart | Week-10 Variance Audit (`70% Claim vs 55% Actual`) |
|---|---|
| ![Gantt Chart](diagrams/08_gantt_milestone_chart.png) | ![Week-10 Burnup](diagrams/09_week10_burnup_variance.png) |

| Critical Path AON Network (`A→B→C→E→G→H→J→K = 20w`) | Navy Blue Risk P×I Matrix & Ranking |
|---|---|
| ![Network Diagram](diagrams/07_network_critical_path.png) | ![Risk Matrix](diagrams/10_risk_pi_matrix.png) |

---

## Key Quality Assurance Highlights (`Deliverable 5`)
* **Boundary Value Analysis (BVA):** 7-point testing for **Slot Start Time (`08:00–20:00`)** and **Service Price (`₹199–₹25,000`)**.
* **Decision Table:** Exhaustive 16-combination / 9-rule table governing **Slot Availability × Skill/Zone Matching × Online Status × Call-Centre Override**.
* **Defect Density:** `20 defects / 16.0 KLOC` = **`1.25 defects/KLOC`** (`0.0625 defects/FP` across `320 FP`).
* **Defect Removal Efficiency (DRE):** $\frac{18}{18 + 2} \times 100$ = **`90.00%`** with `0` Open Critical/High defects at UAT exit.

---

## Direct Links to Deliverables & Study Guide
* [Full Consolidated PDF Report (Navy Blue & White)](QuickFix_SEPM_CaseStudy62_PrinceSingh.pdf)
* [**SEPM Zero-to-Pro Study & Viva Guide (Modules 1–8 + Top 25 Viva Q&A)**](docs/SEPM_Zero_to_Pro_Guide.md)
* [Deliverable 1 — IEEE 830 Software Requirements Specification (SRS)](docs/01-SRS.md)
* [Deliverable 2 — Software Design & UML Package](docs/02-UML-Design.md)
* [Deliverable 3 — Project Plan, Critical Path & Milestone Schedule](docs/03-Project-Plan.md)
* [Deliverable 4 — Week-10 Outcome-Based Status Report](docs/04-Week10-Status.md)
* [Deliverable 5 — QA Test Plan, Defect Log, Defect Density & DRE](docs/05-QA-Test-Plan.md)
* [Deliverable 6 — Risk Register, Issue Log, RMMM & Closure Note](docs/06-Risk-Register.md)
