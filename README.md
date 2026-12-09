# EduPulse
### Student Success, Academic Intelligence, Mentorship & Career Opportunity Management System

EduPulse is a Salesforce-based student success management application designed to bring academic monitoring, student risk identification, mentor allocation, and career-opportunity matching into one platform.

The project demonstrates a combination of Salesforce administration and development: custom data modelling, declarative automation, Apex services and asynchronous processing, Lightning Web Components (LWC), reports, dashboards, permission sets, and email notifications.

> **Project status:** Core prototype functionality has been implemented. Security hardening (especially comprehensive CRUD/FLS enforcement and record-level sharing), final regression testing, and final technical documentation are planned follow-up work. This repository should not be represented as a production-hardened deployment yet.

---

## Table of Contents

- [Overview](#overview)
- [Business Workflow](#business-workflow)
- [Features](#features)
- [Application Screenshots](#application-screenshots)
- [Technology Stack](#technology-stack)
- [Solution Architecture](#solution-architecture)
- [Data Model](#data-model)
- [Automation](#automation)
- [Apex Implementation](#apex-implementation)
- [Lightning Web Components](#lightning-web-components)
- [Reports and Dashboard](#reports-and-dashboard)
- [Security and Access Model](#security-and-access-model)
- [Repository Structure](#repository-structure)
- [Setup and Development](#setup-and-development)
- [Testing Notes](#testing-notes)
- [Known Limitations and Next Steps](#known-limitations-and-next-steps)

---

## Overview

Educational institutions often manage student profiles, academic performance, attendance, mentoring, and placement activities across separate processes. EduPulse models these activities in Salesforce and connects them through a common student record.

The application is designed around the following lifecycle:

1. Maintain student and academic information.
2. Monitor attendance, assessments, and skill development.
3. Calculate a student risk score and classify the risk level.
4. Create an intervention for students who require attention.
5. Allocate an available mentor.
6. Compare student skills and academic information with career opportunities.
7. Track applications and matching results.
8. Record and dispatch relevant notifications.
9. Review institutional information through reports and a dashboard.

### Project goals

- Practise Salesforce Admin and Developer concepts in one realistic application.
- Use declarative automation where it fits and Apex for more involved business logic.
- Build reusable LWC interfaces backed by Apex controllers.
- Demonstrate bulk processing and asynchronous Apex.
- Keep the project source in a Salesforce DX structure for version control.

---

## Business Workflow

```mermaid
flowchart TD
    A[Student Registration] --> B[Academic, Attendance and Assessment Records]
    B --> C[Student Risk Calculation]
    C --> D{Risk Category}
    D -->|Low or Medium| E[Continue Monitoring]
    D -->|High or Critical| F[Check Existing Intervention]
    F --> G[Create Intervention if Required]
    G --> H[Mentor Allocation]
    B --> I[Student Skills]
    I --> J[Internship Matching]
    B --> J
    J --> K[Eligibility Checks and Match Score]
    K --> L[Application Tracking]
    A --> M[Notification Log]
    G --> M
    M --> N[Email Notification Dispatcher]
    C --> O[Risk Analytics and Executive Dashboard]
    J --> O
    L --> O
```

---

## Features

### Student and academic management
- Central student profile.
- Academic records and assessment tracking.
- Attendance records and attendance percentage.
- Student skill records and proficiency information.
- Student 360 view for reviewing related information.

### Student risk assessment
- Weighted risk calculation using attendance, academic performance, assessment performance, and learning progress.
- Risk classification into Low, Medium, High, and Critical.
- Asynchronous recalculation when relevant student data changes.
- Intervention creation for High- and Critical-risk students, with a check for existing open interventions.

### Mentor allocation
- View available mentors.
- Check mentor capacity before assignment.
- Prevent duplicate active/pending mentorship assignments.
- Use record locking during assignment to reduce concurrent capacity conflicts.

### Internship matching
- Calculate a weighted match score from skills, academics, and career interest.
- Check opportunity status and deadline.
- Enforce minimum CGPA, attendance, and mandatory-skill requirements separately from the score.
- Display eligibility and matching results in the Internship Matcher.

### Career readiness simulation
- Explore hypothetical readiness and risk outcomes.
- Keep simulated calculations separate from updates to actual student records.

### Notifications
- Create notification log records for relevant events.
- Dispatch email notifications through a record-triggered Flow.
- Record Sent or Failed status and relevant error information.

---

## Application Screenshots

Add your screenshots to `docs/images/` and use the filenames below, or update the paths to match your chosen filenames. The image slots are intentionally provided for the major application pages.

Create this folder in the repository:

```text
docs/
└── images/
```

### EduPulse Home

![EduPulse Home](docs/images/edupulse-home.png)

<img width="1888" height="907" alt="image" src="https://github.com/user-attachments/assets/fcc452d3-1eb3-47ca-9767-ebf67ec1a6a9" />

<img width="1896" height="913" alt="image" src="https://github.com/user-attachments/assets/387ccf67-08de-4c1e-86e7-5829889d6c02" />

<img width="1875" height="912" alt="image" src="https://github.com/user-attachments/assets/33dc10be-27ca-41c0-b949-8189c8c2e1e4" />


*Application home page with the welcome section and Student Dashboard component.*

### Student Dashboard

![Student Dashboard](docs/images/student-dashboard.png)

<img width="1910" height="905" alt="image" src="https://github.com/user-attachments/assets/3c7b317f-8a30-41b6-a6d6-e531ccb09ae3" />


*Student overview and key academic or performance indicators.*

### Student 360

![Student 360](docs/images/student-360.png)

*Detailed student profile with academic, attendance, performance, risk, and related-record information.*

<img width="1878" height="907" alt="image" src="https://github.com/user-attachments/assets/0847d6c4-5629-43a4-8fce-057a482886e4" />

<img width="1890" height="912" alt="image" src="https://github.com/user-attachments/assets/90432bba-0432-41ec-add8-8a809012abd0" />

<img width="1897" height="905" alt="image" src="https://github.com/user-attachments/assets/efeafd5c-2ca1-4107-94c6-6ff3f548384d" />

<img width="1887" height="910" alt="image" src="https://github.com/user-attachments/assets/30495e3d-aa74-4ed3-abad-570b711f71ce" />

<img width="1897" height="855" alt="image" src="https://github.com/user-attachments/assets/8ac19109-ba9a-4e7d-990b-c431c7216466" />

### Student Management

![Student Management](docs/images/student-management.png)

*Student search, filtering, and record navigation.*

<img width="1907" height="903" alt="image" src="https://github.com/user-attachments/assets/6e9ba6e1-6ec8-4fbd-956f-6e375ec5395a" />

<img width="1915" height="736" alt="image" src="https://github.com/user-attachments/assets/247c1a4b-ab23-40a4-b895-46f9e7e7e772" />

### Risk Analytics

![Risk Analytics](docs/images/risk-analytics.png)

*Student risk overview and analytics.*

<img width="1890" height="905" alt="image" src="https://github.com/user-attachments/assets/1d435d2b-0633-4ece-8665-b8ee0a05ad14" />

<img width="1897" height="912" alt="image" src="https://github.com/user-attachments/assets/36642433-aec3-46c6-9b7f-b1d9c332346d" />

### Internship Matcher

![Internship Matcher](docs/images/internship-matcher.png)

*Student-to-opportunity matching score and eligibility evaluation.*

<img width="1888" height="913" alt="image" src="https://github.com/user-attachments/assets/fb46e373-a3b0-4511-b00a-1a884dbdaf73" />

<img width="1893" height="916" alt="image" src="https://github.com/user-attachments/assets/dd1c7736-799c-4b67-89ed-12d0dfd17ebc" />


### Career Readiness Simulator

![Career Readiness Simulator](docs/images/career-readiness-simulator.png)

*Hypothetical career-readiness and projected-risk calculation.*

<img width="1898" height="903" alt="image" src="https://github.com/user-attachments/assets/da0bc004-c0a7-4bbd-b396-70bc3b78e5c3" />

<img width="1905" height="921" alt="image" src="https://github.com/user-attachments/assets/085cc3c2-5b39-46fc-bb2d-55f06c2c4264" />

<img width="1887" height="907" alt="image" src="https://github.com/user-attachments/assets/2daa41ed-d438-41b6-b4bd-8c038f132621" />

<img width="1877" height="842" alt="image" src="https://github.com/user-attachments/assets/59d581db-4c07-4b50-9573-5df280413ba8" />


### Mentor Allocation

![Mentor Allocation](docs/images/mentor-allocation.png)

*Mentor availability, capacity, and student assignment interface.*

<img width="1906" height="912" alt="image" src="https://github.com/user-attachments/assets/e50cd3ed-3ea6-418f-9d2f-faa427a884bb" />



## Technology Stack

| Area | Technologies |
|---|---|
| Platform | Salesforce |
| Development model | Salesforce DX |
| Backend | Apex |
| Frontend | Lightning Web Components |
| Declarative automation | Salesforce Flow |
| Data | Salesforce custom objects, fields, relationships, formulas, and roll-up summaries |
| Asynchronous processing | Queueable Apex, Batch Apex, Scheduled Apex |
| Analytics | Salesforce Reports and Dashboards |
| Source control | Git |
| Development tools | Visual Studio Code, Salesforce CLI, Salesforce Extension Pack |

---

## Solution Architecture

```mermaid
flowchart TB
    U[Salesforce Users] --> UI[EduPulse Lightning App]
    UI --> LWC[Lightning Web Components]
    LWC --> CTRL[Apex Controllers]
    CTRL --> SVC[Apex Services and Handlers]
    SVC --> DB[(Salesforce Data Model)]
    DB --> FLOW[Record-Triggered Flows]
    DB --> TRG[Apex Triggers]
    TRG --> Q[Queueable Apex]
    Q --> B[Batch Apex]
    SCH[Scheduled Apex] --> B
    FLOW --> N[Notification Log]
    N --> EMAIL[Email Dispatch Flow]
    DB --> R[Salesforce Reports and Dashboard]
```

The application uses a layered approach:

- **User interface:** Lightning pages and LWC components.
- **Controller layer:** Apex controllers expose data and actions to LWCs.
- **Business logic:** Apex services and trigger handlers implement calculations and business rules.
- **Automation:** Flows handle record-driven processes and notifications.
- **Data layer:** Custom Salesforce objects and their relationships store application data.
- **Analytics:** Reports and dashboard components provide operational visibility.

---

## Data Model

EduPulse uses 14 custom objects.

| Custom Object | Purpose |
|---|---|
| `Student__c` | Central student profile |
| `Academic_Record__c` | Student academic history |
| `Attendance_Record__c` | Attendance information |
| `Assessment__c` | Assessment results |
| `Skill__c` | Skill catalogue |
| `Student_Skill__c` | Student-to-skill association and proficiency |
| `Mentor__c` | Mentor profile, expertise, and capacity |
| `Mentorship__c` | Student-mentor assignment |
| `Intervention__c` | Student support and intervention tracking |
| `Career_Opportunity__c` | Internship and career opportunities |
| `Opportunity_Skill__c` | Skills associated with an opportunity |
| `Application__c` | Student applications |
| `Matching_Result__c` | Student-opportunity matching results |
| `Notification_Log__c` | Notification details and dispatch status |

The data model uses a combination of master-detail and lookup relationships according to the ownership and lifecycle requirements of the related records. Student academic and activity records are connected to the central student record, while independently managed entities such as mentors and skills are referenced through lookups where appropriate.

---

## Automation

### Record-triggered Flows

| Flow | Purpose |
|---|---|
| `Student_Registration_Notification` | Creates a welcome notification when a student is registered. |
| `Attendance_Alert_Automation` | Creates an alert when attendance falls below the configured threshold of 75%. |
| `Assessment_Performance_Alert` | Creates an alert when assessment percentage falls below 40%. |
| `Student_Risk_Classification` | Assigns a risk category based on the student's risk score. |
| `High_Risk_Intervention_Automation` | Creates an intervention for High- or Critical-risk students when an appropriate open intervention does not already exist. |
| `Notification_Email_Dispatcher` | Resolves the recipient, sends the email, and updates notification status or error details. |

The first five flows implement the main student and academic automation scenarios. The notification dispatcher is an additional Flow that handles email delivery from notification log records.

---

## Apex Implementation

### Risk calculation

The risk calculation uses the following component weights:

| Component | Weight |
|---|---:|
| Attendance | 30% |
| Academic performance | 30% |
| Assessment performance | 25% |
| Learning progress | 15% |
| **Total** | **100%** |

Risk categories:

| Score | Category |
|---:|---|
| 0–30 | Low |
| 31–60 | Medium |
| 61–80 | High |
| 81–100 | Critical |

The service accounts for missing input categories rather than automatically treating every missing value as poor performance. Risk category assignment is handled separately by the Student Risk Classification Flow.

### Apex components

| Component | Responsibility |
|---|---|
| `StudentRiskService` | Calculates student risk scores. |
| `StudentRiskQueueable` | Runs risk recalculation asynchronously. |
| `StudentRiskBatch` | Supports recalculation across larger student populations. |
| `StudentRiskScheduler` | Schedules periodic risk recalculation. |
| `StudentRiskTriggerHandler` | Coordinates risk recalculation from relevant data changes. |
| `InternshipMatchingService` | Calculates match scores and checks opportunity eligibility. |
| `MentorAllocationController` | Retrieves mentors and handles mentor assignment and capacity checks. |
| `RiskAnalyticsController` | Supplies risk analytics data to the UI. |
| `StudentManagementController` | Supports student search and filtering. |
| `Student360Controller` | Supplies student detail and related information. |
| `StudentDashboardController` | Supplies dashboard information. |
| `CareerReadinessController` | Calculates hypothetical career-readiness projections. |
| `InternshipMatchingController` | Exposes internship matching operations to the LWC. |

### Internship matching formula

The matching score is based on:

| Factor | Weight |
|---|---:|
| Skill match | 50% |
| Academic match | 30% |
| Career-interest match | 20% |
| **Total** | **100%** |

Eligibility is evaluated independently. An opportunity must be active and within its deadline, and the student must satisfy its minimum CGPA, attendance, and mandatory-skill requirements. A high match score does not override a failed eligibility requirement.

### Trigger design

Relevant record triggers delegate work to handler and service classes rather than containing the full business logic inside the trigger body. The risk recalculation logic considers changes to attendance, academic records, assessments, and student skills, including relevant delete and undelete scenarios.

---

## Lightning Web Components

| Component | Purpose |
|---|---|
| `studentDashboard` | Student overview and performance information |
| `student360` | Detailed student profile and related records |
| `studentManagement` | Student search, filtering, and navigation |
| `riskAnalytics` | Risk analytics and risk distribution |
| `internshipMatcher` | Internship matching and eligibility |
| `careerReadinessSimulator` | Hypothetical readiness and risk simulation |
| `mentorAllocation` | Mentor availability and assignment |

The LWCs are exposed through separate Lightning App Pages and the EduPulse application navigation. The EduPulse Home page includes a welcome section and the Student Dashboard component.

---

## Reports and Dashboard

Five reports were created:

1. **Student Performance Overview** – student academic and performance indicators.
2. **Attendance Analysis** – attendance information and student grouping.
3. **High-Risk Students** – High- and Critical-risk student records.
4. **Mentor Allocation and Capacity** – mentor workload and capacity information.
5. **Internship Applications and Placement Outcomes** – application status and placement-related information.

The `EduPulse Executive Dashboard` contains five components:

- Department Performance
- Attendance Overview
- Student Risk Distribution
- Mentor Workload
- Application Status

---

## Security and Access Model

Four permission sets were created as the initial role-based access model:

- `EduPulse_Admin`
- `EduPulse_Mentor`
- `EduPulse_Placement_Officer`
- `EduPulse_Student`

The intended access model separates administrative management, mentor access, placement operations, and student-facing access.

**Security status:** Permission sets have been created, but comprehensive security hardening remains a follow-up task. In particular:

- Review object-level Create, Read, Edit, and Delete permissions for every role.
- Configure field-level security for sensitive and system-maintained fields.
- Configure and verify organization-wide defaults and record-level sharing.
- Review Apex sharing, CRUD, and FLS enforcement.
- Test access using representative users for each role.

The Student permission set is a foundation for a future student-facing access model. The current student data model uses `Student__c` records; those records are not automatically Salesforce user accounts. External student login would require a separately designed Experience Cloud solution and appropriate licensing.

---

## Repository Structure

This is a Salesforce DX source-format project. The main Salesforce metadata is maintained under `force-app/main/default`.

```text
EduPulse/
├── force-app/
│   └── main/
│       └── default/
│           ├── applications/
│           ├── classes/
│           ├── dashboards/
│           ├── flexipages/
│           ├── flows/
│           ├── layouts/
│           ├── lwc/
│           ├── objects/
│           ├── permissionsets/
│           ├── reports/
│           ├── tabs/
│           └── triggers/
├── docs/
│   └── images/
├── .forceignore
├── sfdx-project.json
└── README.md
```

The exact folders in a local checkout depend on the metadata included in that checkout. Salesforce DX stores metadata in source format so it can be managed and versioned with source control.

---

## Setup and Development

### Prerequisites

- A Salesforce org with the required features and permissions.
- Salesforce CLI (`sf`).
- Visual Studio Code.
- Salesforce Extension Pack.
- Git.

### Clone the repository

```bash
git clone <YOUR_REPOSITORY_URL>
cd EduPulse
```

### Authorize a Salesforce org

```bash
sf org login web --alias EduPulseOrg --set-default
```

Complete the browser-based Salesforce login.

### Deploy project metadata

```bash
sf project deploy start --target-org EduPulseOrg
```

For a first deployment to a new org, review dependencies, org prerequisites, permission sets, and metadata compatibility. A successful deployment of source metadata does not by itself create representative business records or verify every end-to-end workflow.

### Run Apex tests

```bash
sf apex run test --target-org EduPulseOrg --test-level RunLocalTests --wait 30
```

Review the test output and address any org-specific prerequisites or failures.

### Retrieve org changes

```bash
sf project retrieve start --target-org EduPulseOrg
```

Retrieve only the metadata types and components you intend to bring into source control when working with an org that contains unrelated configuration.

---

## Testing Notes

The project was tested incrementally during implementation. Previously reported checkpoints included:

- Day 4 risk-engine regression: 13 tests passed.
- Day 5 regression: 15 tests passed, with reported org-wide coverage of 89%.
- Day 6 matching-engine regression: 25 tests passed, with reported org-wide coverage of 93% and 100% coverage for `InternshipMatchingService`.

These are historical checkpoint results from different test runs, not a single final test execution. A fresh full regression run should be completed after the security changes.

Functional scenarios previously exercised included:

- Student registration notification creation.
- Low-attendance and low-assessment alert creation.
- Risk classification and intervention creation.
- Internship match score and eligibility checks.
- Mentor assignment and duplicate-assignment prevention.
- Career-readiness simulation without changing actual student records.
- Notification email dispatch, with the test email observed in Gmail Spam.

---

## Known Limitations and Next Steps

The following items are planned improvements or areas requiring final verification:

1. Complete CRUD and FLS enforcement across Apex entry points.
2. Define and verify record-level sharing for each intended user role.
3. Review page layouts and field visibility for all 14 objects.
4. Add or complete controller and edge-case test coverage.
5. Run a fresh full regression suite after security changes.
6. Review mentor capacity reconciliation when mentorship status changes.
7. Consider pagination and search improvements for Student Management.
8. Review duplicate matching-result handling.
9. Align or document the different academic inputs used by the risk engine and readiness simulator.
10. Prepare final architecture, data-model, automation, Apex, LWC, security, and deployment documentation.

---

## Learning Outcomes

Through EduPulse, the project provides practical experience with:

- Salesforce data modelling and relationships.
- Formula fields, roll-up summaries, and validation rules.
- Record-triggered Flows and fault handling.
- Apex classes, triggers, handlers, and service-layer design.
- SOQL, DML, bulk processing, and Apex testing.
- Queueable, Batch, and Scheduled Apex.
- Lightning Web Components and Apex integration.
- Reports, dashboards, permission sets, and application configuration.
- Git-based version control and Salesforce DX workflows.

---

## Disclaimer

EduPulse is an educational portfolio project built to demonstrate Salesforce platform capabilities. It is not presented as a production-ready student information system. Before real institutional use, it would require a formal security review, privacy and data-governance controls, deployment validation, operational monitoring, and appropriate user licensing.

---

## References

- [Salesforce DX Project Setup](https://developer.salesforce.com/docs/platform/sfdx-dev/guide/sfdx-dev-workspace-setup.html)
- [Salesforce DX Project Structure and Source Format](https://developer.salesforce.com/docs/platform/sfdx-dev/guide/sfdx-dev-source-file-format.html)
- [Salesforce CLI Documentation](https://developer.salesforce.com/tools/sfdxcli)
