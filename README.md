# 🏦 Digital Personal Loan Application & Processing System (BFSI — Business Analyst Portfolio)

> **Domain:** `BFSI | Retail Lending` &nbsp;•&nbsp; **Role:** `Business Analyst` &nbsp;•&nbsp; **Methodology:** `Hybrid (Waterfall + Agile)` &nbsp;•&nbsp; **Status:** `UAT & RTM Complete`


## 📌 Project Overview
**Client / Organization:** Wealth & Premier Banking  
**Business Analyst:** Suraj Ringne  

Currently, retail personal loan applications at **Wealth & Premier Banking** rely heavily on physical branch visits, paper forms, manual document checks, and offline handoffs between branch staff and the Credit Risk Team. This leads to high turnaround time (TAT), manual data entry errors, and zero real-time tracking for applicants.

This end-to-end **Business Analysis portfolio project** defines the transformation into a self-service **Digital Personal Loan Application & Processing System (LOS)**—covering process modeling, business and functional specifications, BFSI underwriting rules, Agile user stories, UAT test design, and 100% bidirectional traceability.

---

## 🎯 Key Business Objectives
* **BO-01:** Enable 100% online personal loan onboarding with secure 6-digit Mobile OTP authentication.
* **BO-02 & BO-03:** Eliminate paper forms and reduce KYC turnaround time through automated PAN/Aadhaar eKYC and ₹1 bank account penny-drop verification.
* **BO-04:** Automate credit bureau (CIBIL) pulls and policy rule evaluation (FOIR & CIBIL thresholds) for instant eligibility decisions.
* **BO-05 to BO-07:** Reduce application-to-disbursement TAT and improve customer experience through real-time portal tracking and automated SMS/Email alerts.

---

## ⚙️ Core BFSI Domain & System Rules Covered
* **Eligibility & Compliance Rules:** Applicant age (21–60 years), Indian residency, mandatory PAN & Aadhaar eKYC prior to bureau pull, and full audit logging.
* **Credit Underwriting Logic:** Minimum CIBIL score thresholds (`≥ 700` standard processing; `≥ 750` instant approval) and Fixed Obligation to Income Ratio (**FOIR ≤ 50%**).
* **API & Third-Party Integrations:** SMS/Email Gateway, NSDL/UIDAI eKYC APIs, CIBIL Credit Bureau API, Bank Penny-Drop Verification, and Core Banking System (CBS) IMPS/NEFT disbursement.
* **Exception & Error Handling:** Inline form validation, duplicate PAN/mobile checks, file format/size enforcement (`PDF/JPG/PNG ≤ 5 MB`), and API timeout retry queues.

---

## 📂 Repository Deliverables & Artifacts

| Phase | Artifact | Description | Folder |
| :--- | :--- | :--- | :--- |
| **01. Process Analysis** | **As-Is & To-Be Process Flowcharts** | Visual BPMN/process diagrams mapping current manual branch bottlenecks vs. future automated digital workflows. | [`01_Process_Modeling`](./01_Process_Modeling) |
| **02. Requirements** | **Business Requirements Document (BRD)** | Project scope (MVP vs. Phase 2), business objectives, KPIs, stakeholder register, and non-functional requirements (NFRs). | [`02_Requirements_Documentation`](./02_Requirements_Documentation) |
| **03. Functional Specs** | **Functional Requirements Document (FRD)** | Detailed system behaviors (`FRD-01` to `FRD-12`), user roles, lending business rules, I/O matrices, validation rules, and API integrations. | [`02_Requirements_Documentation`](./02_Requirements_Documentation) |
| **04. Agile Backlog** | **User Stories & Acceptance Criteria** | 5 core MVP User Stories (`US-01` to `US-05`) broken down into 25 testable Acceptance Criteria (`AC-01` to `AC-25`). | [`03_Agile_User_Stories_and_AC`](./03_Agile_User_Stories_and_AC) |
| **05. Quality Assurance** | **UAT Scenarios & Test Cases** | 8 UAT Scenarios (`UAT-S01` to `UAT-S08`) and 8 positive/negative Test Cases (`TC-001` to `TC-008`) with preconditions and expected outcomes. | [`04_UAT_and_Traceability`](./04_UAT_and_Traceability) |
| **06. Traceability** | **Requirement Traceability Matrix (RTM)** | Bidirectional traceability workbook (`BR ↔ FRD ↔ US ↔ AC ↔ UAT`) with KPI summary cards and live UAT status tracking. | [`04_UAT_and_Traceability`](./04_UAT_and_Traceability) |

---

## 🛠️ Business Analysis Tools & Skills Demonstrated
* **Requirements Engineering:** BRD, FRD, Gap Analysis, As-Is / To-Be Process Modeling, Scope Management (MVP Phasing)
* **Agile & Testing:** Epics, User Stories, Acceptance Criteria, UAT Test Case Design, Bidirectional RTM
* **BFSI / Lending Domain:** Retail Personal Loans, Loan Origination System (LOS), KYC/AML, CIBIL, FOIR, Penny-Drop Verification
* **Tools:** Microsoft Excel, Microsoft Word / PDF Documentation, Process Diagramming, Jira / GitHub

---

## 📬 Connect With Me
* **Name:** Suraj Ringne  
* **Background:** BBA Graduate | MBA (Finance) Candidate | CPBFI Certified (Bajaj Finserv)  
* **LinkedIn:** [www.linkedin.com/in/suraj-ringne]  
* **Email:** [surajdagdubaringne@gmail.com]
