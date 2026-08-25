# AS-IS Process

```mermaid
flowchart TD
    A[Partner or resident requests workshop] --> B[Email or phone request received]
    B --> C{Staff member knows what to do?}
    C -- Yes --> D[Manually check venue and facilitator]
    C -- No --> E[Ask manager for guidance]
    E --> D
    D --> F[Create flyer or reuse old material]
    F --> G[Promote through available channels]
    G --> H[Registrations captured in email, paper, or spreadsheet]
    H --> I[Workshop delivered]
    I --> J{Feedback collected?}
    J -- Sometimes --> K[Manual feedback summary]
    J -- No --> L[No formal outcome evidence]
    K --> M[Ad hoc management update]
    L --> M
```

## Current-State Issues

| Issue | Impact |
|---|---|
| No standard intake record | Requests can be lost or incomplete |
| No content owner | Materials may become outdated |
| Inconsistent registration | Attendance and accessibility needs are hard to forecast |
| Manual status tracking | Managers lack visibility before delivery day |
| No standard referral workflow | Staff may be unsure how to respond to active scam concerns |
| Weak feedback capture | Program impact is difficult to demonstrate |


---

# TO-BE Process

```mermaid
flowchart TD
    A[Workshop request received] --> B[Create request record]
    B --> C[Assess audience, location, capacity, accessibility, language needs]
    C --> D{Approve workshop?}
    D -- No --> E[Record reason and notify requester]
    D -- Yes --> F[Create Jira story and readiness checklist]
    F --> G[Confirm venue and facilitator]
    G --> H[Prepare approved content pack and handouts]
    H --> I[Run promotion checklist]
    I --> J[Capture registrations]
    J --> K[Confirm final readiness two business days before event]
    K --> L{Ready?}
    L -- No --> M[Escalate blocker and resolve]
    M --> K
    L -- Yes --> N[Deliver workshop]
    N --> O[Record attendance, feedback, referrals]
    O --> P[Update dashboard dataset]
    P --> Q[Review outcomes and lessons learned]
```

## Control Points

| Control Point | Owner | Evidence |
|---|---|---|
| Request assessment | Community Services Coordinator | Completed intake record |
| Privacy review | Privacy Officer | Approved registration and feedback fields |
| Content approval | Program Manager | Approved content pack |
| Readiness check | Workshop Coordinator | Checklist complete two business days before event |
| Referral handling | Facilitator | De-identified referral count and escalation note |
| Reporting update | Reporting Analyst | Dashboard refreshed |

