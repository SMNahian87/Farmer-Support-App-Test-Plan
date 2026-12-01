# Simple Mobile App to Support Farmers (SMASF) — Software Test Plan (`TP-SMASF-1.0`)

A formal **Software Quality Assurance and Testing (SQAT)** Test Plan (`TP-SMASF-1.0`, Version 1.0) for **Simple Mobile App to Support Farmers (SMASF)**. Authored at **American International University-Bangladesh (AIUB)**, this document defines the end-to-end verification strategy, COCOMO effort estimation, testing toolchain, Requirement Traceability Matrix (RTM), entry/exit quality gates, Gantt schedule, and risk contingency plan for the Android release.

> **Full Test Plan Document:** [`SQAT S M Nahian (final report pdf).pdf`](./SQAT%20S%20M%20Nahian%20(final%20report%20pdf).pdf)

---

## Document Metadata

* **Test Plan Identifier:** `TP-SMASF-1.0` (Version 1.0 Approved)
* **Target System:** Simple Mobile App to Support Farmers (SMASF — Android Platform)
* **Author / QA Lead:** S M Nahian (`23-51270-1`)
* **Supervisor:** Abhijit Bhowmik (Department of Computer Science, AIUB)
* **Baseline Reference:** SMASF Software Requirements Specification (Fall 2025–26)

---

## Project Estimation & Schedule (COCOMO)

Project effort and timeline constraints are derived using the **Basic COCOMO (Organic Mode)** model based on an estimated size of **3 KLOC (3,000 lines of code)**:

| Metric / Phase | Value / Window |
| :--- | :--- |
| **Estimation Model** | Basic COCOMO (Organic Mode) |
| **Estimated Size** | 3 KLOC (3,000 LOC) |
| **Total Development Effort** | 7.6 Person-Months |
| **Total Development Duration** | ~5.4 Months (22 Weeks) |
| **Formal QA & Testing Window** | Weeks 12 – 20 (9 Weeks including sign-off) |

---

## Testing Strategy, Levels & Toolchain

```mermaid
flowchart LR
    A[Test Planning: W12] --> B[Test Case Design & RTM: W13]
    B --> C[Unit & API Testing: W13–W14]
    C --> D[System Testing Phase 1: W14–W15]
    D --> E[Defect Fixing & Retesting: W16]
    E --> F[Non-Functional, Regression & Exploratory: W17]
    F --> G[Acceptance & Sign-Off: W18–W19]
```

### Testing Levels & Tools

| Testing Level / Activity | Scope & Objective | Tools Used |
| :--- | :--- | :--- |
| **Unit Testing** | Isolated component and business logic verification (`User`, `Farmer`, `Product`, `Order`) | **Jest** |
| **Integration Testing** | Module interaction & external API verification (Firebase Auth, Weather API) | **Postman**, Manual on Device |
| **System Testing** | End-to-end functional, UI/UX, and critical smoke workflows across all 5 roles | **Android Emulator**, Physical Android Device, **Detox** |
| **Acceptance Testing** | Validation against SRS user stories (`FR-01` – `FR-18`) and real-world scenarios | Manual Exploratory Testing |
| **Performance & Security** | App launch speed, memory usage, RBAC enforcement, and input validation | **Android Profiler** |
| **Test & Defect Management** | Test case tracking, RTM logging, CI/CD automation, and Gantt scheduling | **Google Sheets**, **GitHub Issues**, **GitHub Actions**, **GanttPRO** |

---

## Scope, Quality Gates & Risk Management

* **Requirements Coverage & Prototypes:** Maps all **18 Functional Requirements (`FR-01` – `FR-18`)** and **5 System Quality Attributes** (Availability, Performance, Usability, Maintainability, Security) alongside high-fidelity **Figma** UI prototypes for all five user dashboards, plus detailed executed test cases (`TC 01` – `TC 05`).
* **Exclusions:** Third-party Weather API internal accuracy, OS-level Android push delivery mechanisms, hardware GPS/camera sensor calibration, iOS compatibility, and browser-based web admin panels.
* **Entry & Exit Criteria:**
  * *Entry:* Core features (`FR-01` – `FR-16`) merged to `main`, **≥ 80% Jest unit test coverage**, Firebase & Android emulator configured, and zero open blocker defects.
  * *Exit:* **100% test case execution**, **> 95% overall pass rate**, **0 open critical defects** (≤ 2 high-severity defects with approved workarounds), app launch `< 5s`, and API response `< 10s`.
* **Risk & Contingency Matrix:** Identifies **8 project and QA risks (`R-01` – `R-08`)**—including sole tester unavailability, emulator/device failure, Weather API rate limits, Detox automation learning curve, and deadline pressure—with concrete mitigation and contingency plans.

---

## Repository Structure

```text
Farmer-Support-App-Test-Plan/
├── SQAT S M Nahian (final report pdf).pdf   # Complete 24-page Software Test Plan (TP-SMASF-1.0)
└── README.md                                # Test plan overview, COCOMO metrics & QA strategy
```