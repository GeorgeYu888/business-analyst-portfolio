# Business Requirements Document

## Executive Summary

The project will establish a repeatable operating model for planning, promoting, delivering, and evaluating senior scam-prevention workshops. The model will reduce operational inconsistency, improve readiness, protect participant privacy, and give management a clear view of workshop coverage, attendance, confidence uplift, and referral activity.

## Business Outcomes

| Outcome ID | Outcome |
|---|---|
| BO-01 | Community services can schedule and deliver workshops through a standard workflow |
| BO-02 | Participants receive consistent, accessible scam-prevention education |
| BO-03 | High-risk disclosures are handled through a safe referral pathway |
| BO-04 | Program performance is measured through consistent data fields |
| BO-05 | Staff can track planning tasks through Jira and documentation through Confluence |

## Business Requirements

| ID | Requirement | Priority | Acceptance Criteria |
|---|---|---|---|
| BR-01 | The team must define a standard workshop lifecycle from request intake to post-event reporting. | Must | Lifecycle includes intake, planning, promotion, registration, delivery, feedback, referral, and reporting. |
| BR-02 | The team must maintain a standard content pack. | Must | Content pack includes common scam types, red flags, safety steps, reporting pathways, and facilitator notes. |
| BR-03 | The team must capture workshop registrations consistently. | Must | Registration record includes workshop ID, name or attendance alias, contact preference if required, accessibility/language needs, and consent status. |
| BR-04 | The team must avoid unnecessary sensitive data collection. | Must | Forms do not request bank details, exact losses, passwords, identity documents, or detailed personal scam narratives. |
| BR-05 | The team must track workshop readiness. | Must | Each workshop has checklist status for venue, facilitator, content, promotion, registration, handouts, referral sheet, and feedback form. |
| BR-06 | The team must capture attendance and feedback. | Must | Attendance and confidence-rating fields are captured for dashboard reporting. |
| BR-07 | The team must define a referral pathway for active scam concerns. | Must | Facilitator guide includes escalation rules and trusted referral contacts. |
| BR-08 | The team must report program KPIs. | Should | Dashboard shows sessions, attendance, attendance rate, confidence uplift, satisfaction, referrals, and locations. |
| BR-09 | The workflow must support low-digital-literacy participants. | Must | Phone-assisted registration and paper feedback options are documented. |
| BR-10 | The team must maintain delivery tasks in Jira. | Should | Jira backlog contains epics, stories, subtasks, sprint, and workflow columns. |

## Business Rules

| Rule ID | Rule |
|---|---|
| RULE-01 | Staff must never ask participants to reveal passwords, banking credentials, one-time codes, or remote-access permissions. |
| RULE-02 | If a participant reports an active scam, facilitators must pause detailed group discussion and follow the referral pathway. |
| RULE-03 | Workshop attendance can be reported in aggregate without publishing personally identifiable participant details. |
| RULE-04 | Content must be reviewed before public distribution if it contains reporting instructions, bank contact guidance, or legal/financial disclaimers. |
| RULE-05 | Any dashboard dataset used externally must be de-identified and aggregated where possible. |


---

# Functional Requirements

## Intake and Scheduling

| ID | Requirement | Priority |
|---|---|---|
| FR-01 | Create a workshop request record with proposed location, audience, date range, partner contact, expected capacity, and language/accessibility needs. | Must |
| FR-02 | Approve or reject a workshop request with reason. | Must |
| FR-03 | Assign a facilitator and backup facilitator. | Must |
| FR-04 | Track venue confirmation and accessibility checks. | Must |

## Promotion and Registration

| ID | Requirement | Priority |
|---|---|---|
| FR-05 | Generate a workshop promotion checklist. | Must |
| FR-06 | Track promotion channels such as senior centre newsletter, library posters, council website, partner email, and phone outreach. | Should |
| FR-07 | Capture registrations from online form, phone, walk-in staff entry, and partner referrals. | Must |
| FR-08 | Capture accessibility and language support requests. | Must |

## Delivery

| ID | Requirement | Priority |
|---|---|---|
| FR-09 | Produce a delivery run sheet for each workshop. | Must |
| FR-10 | Track whether handouts, slides, referral sheet, sign-in sheet, and feedback forms are ready. | Must |
| FR-11 | Record attendance count and no-show count. | Must |
| FR-12 | Record issue notes without collecting unnecessary sensitive personal data. | Must |

## Feedback and Reporting

| ID | Requirement | Priority |
|---|---|---|
| FR-13 | Capture pre-workshop and post-workshop confidence ratings. | Must |
| FR-14 | Capture satisfaction rating and optional free-text feedback. | Should |
| FR-15 | Record referral count by type. | Should |
| FR-16 | Produce a Power BI dashboard from workshop and attendance data. | Should |

## Jira / Confluence Delivery Management

| ID | Requirement | Priority |
|---|---|---|
| FR-17 | Maintain delivery work in Jira using epics, stories, subtasks, sprint, and workflow status. | Must |
| FR-18 | Maintain BA documentation in Confluence-style pages. | Should |
| FR-19 | Link requirements to backlog items and UAT test cases. | Should |


---

# Non-Functional Requirements

| ID | Category | Requirement | Acceptance Criteria |
|---|---|---|---|
| NFR-01 | Accessibility | Workshop materials must be readable by older residents. | Minimum 14pt body text for print handouts, high contrast, plain English, minimal jargon. |
| NFR-02 | Privacy | The workflow must minimise personal and sensitive data collection. | No passwords, bank details, exact loss amount, or identity-document data captured. |
| NFR-03 | Security | Staff must use approved storage locations for registration and feedback data. | Files stored in council-approved Microsoft 365/SharePoint location with role-based access. |
| NFR-04 | Usability | Staff must be able to use the process without specialist technical skills. | Run sheet, checklist, and templates are understandable without system training. |
| NFR-05 | Reporting | Data fields must support consistent KPI reporting. | Dataset includes workshop ID, date, location, capacity, registered, attended, ratings, and referral counts. |
| NFR-06 | Auditability | Key decisions must be traceable. | Decision log records date, decision, owner, rationale, and impact. |
| NFR-07 | Maintainability | Content pack must be easy to update as scam trends change. | Content owner and review cadence are documented. |


---

# Requirements Traceability Matrix

| Requirement | Jira Item | Test Case | KPI / Evidence |
|---|---|---|---|
| BR-01 Standard workshop lifecycle | SSPW-1, SSPW-11 | UAT-01 | Approved TO-BE process |
| BR-02 Standard content pack | SSPW-2, SSPW-3, SSPW-4 | UAT-02 | Content approval complete |
| BR-03 Consistent registration | SSPW-8, SSPW-9 | UAT-03 | Registration completeness rate |
| BR-04 Data minimisation | SSPW-9, SSPW-19 | UAT-04 | Privacy review sign-off |
| BR-05 Readiness tracking | SSPW-10, SSPW-12 | UAT-05 | Workshop readiness score |
| BR-06 Attendance and feedback | SSPW-16, SSPW-17 | UAT-06 | Attendance rate, feedback response rate |
| BR-07 Referral pathway | SSPW-5, SSPW-18 | UAT-07 | Referral pathway completion |
| BR-08 KPI dashboard | SSPW-20, SSPW-21 | UAT-08 | Dashboard published for sponsor review |
| BR-09 Low-digital-literacy support | SSPW-7, SSPW-9 | UAT-09 | Assisted registration scenario passes |
| BR-10 Jira delivery tracking | SSPW-22 | UAT-10 | Board contains epics, stories, sprint workflow |

