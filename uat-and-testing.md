# UAT Test Cases

| Test ID | Scenario | Steps | Expected Result | Requirement |
|---|---|---|---|---|
| UAT-01 | Create approved workshop lifecycle | Review TO-BE process and confirm all stages from intake to reporting exist | Sponsor confirms lifecycle is complete | BR-01 |
| UAT-02 | Review content pack | Check presentation, handout, and referral guide | Content is accurate, plain-English, and approved | BR-02 |
| UAT-03 | Register participant through assisted entry | Staff enters phone registration with accessibility need | Registration saved with required fields only | BR-03, BR-09 |
| UAT-04 | Validate privacy-safe data capture | Review form fields for sensitive data | No bank details, passwords, exact loss amount, or unnecessary sensitive details requested | BR-04 |
| UAT-05 | Complete readiness checklist | Mark venue, facilitator, content, promotion, handouts, referral sheet, and feedback form | Workshop readiness status becomes complete | BR-05 |
| UAT-06 | Capture attendance and feedback | Enter registered, attended, no-show, pre-confidence, post-confidence, satisfaction | Dataset supports KPI calculation | BR-06 |
| UAT-07 | Handle active scam disclosure | Facilitator follows referral pathway scenario | Participant is referred safely without collecting unnecessary details | BR-07 |
| UAT-08 | Refresh dashboard | Load sample dataset into Power BI and review visual outputs | Dashboard shows required KPIs and filters | BR-08 |
| UAT-09 | Low digital literacy participant journey | Participant registers by phone and completes paper feedback | Workflow supports offline or assisted pathway | BR-09 |
| UAT-10 | Jira board workflow | Move a story from To Do to In Progress to Done | Board visually tracks progress correctly | BR-10 |


---

Defect ID,Date Raised,Raised By,Related Requirement,Severity,Description,Expected Result,Actual Result,Owner,Status,Resolution
DEF-001,2026-08-25,BA,BR-03,Medium,Sample defect entry for registration validation,Phone number optional when no follow-up needed,Form requires phone number for all entries,Workshop Coordinator,Open,

