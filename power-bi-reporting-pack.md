# KPI Dictionary

| KPI | Definition | Calculation | Target |
|---|---|---|---:|
| Workshops Delivered | Count of completed workshop sessions | Count of workshop IDs with status `Delivered` | 6 pilot sessions |
| Attendance Rate | Share of registered participants who attended | Attended / Registered | 75%+ |
| Average Satisfaction | Average post-workshop satisfaction score | Average of 1-5 satisfaction rating | 4.2+ |
| Confidence Uplift | Change in average participant confidence | Average post-confidence minus average pre-confidence | +1.0 on 1-5 scale |
| Feedback Response Rate | Share of attendees who submitted feedback | Feedback responses / Attended | 60%+ |
| Referral Rate | Share of attendees receiving referral information | Referral count / Attended | Monitor only |
| Readiness Completion | Share of readiness checklist items completed before event | Completed readiness items / total readiness items | 100% two business days before event |

## Recommended Power BI Pages

1. Executive Overview
2. Attendance and Coverage
3. Confidence and Satisfaction
4. Referral and Risk Signals
5. Workshop Readiness

## Recommended Visuals

- KPI cards: workshops delivered, attendance rate, confidence uplift, satisfaction
- Bar chart: attendance by location
- Line chart: attendance and feedback response by session date
- Stacked bar: scam topics covered by workshop
- Matrix: readiness checklist by workshop
- Slicer: location, partner type, language support, session status


---

# Power BI Dashboard Specification

## Audience

Community Safety Program Manager, Community Services Coordinator, Reporting Analyst.

## Business Questions

1. Are workshops being delivered as planned?
2. Which locations have the highest registration demand?
3. Are older residents reporting improved confidence after the session?
4. Are sessions operationally ready before delivery?
5. How many participants require referral information or follow-up support?

## Dataset Tables

| Table | Grain | Purpose |
|---|---|---|
| `workshops.csv` | One row per workshop | Session metadata, location, capacity, readiness, delivery status |
| `attendance_feedback.csv` | One row per workshop feedback summary | Registration, attendance, ratings, referrals |
| `readiness_checklist.csv` | One row per checklist item per workshop | Operational readiness tracking |

## Data Model

```mermaid
erDiagram
    WORKSHOPS ||--o{ ATTENDANCE_FEEDBACK : has
    WORKSHOPS ||--o{ READINESS_CHECKLIST : has
    WORKSHOPS {
        string workshop_id
        date workshop_date
        string location
        string partner_type
        int capacity
        string status
    }
    ATTENDANCE_FEEDBACK {
        string workshop_id
        int registered_count
        int attended_count
        float pre_confidence_avg
        float post_confidence_avg
        float satisfaction_avg
        int referral_count
    }
    READINESS_CHECKLIST {
        string workshop_id
        string checklist_item
        string owner
        string status
    }
```

## DAX Measures

```DAX
Workshops Delivered = COUNTROWS(FILTER(workshops, workshops[status] = "Delivered"))

Attendance Rate = DIVIDE(SUM(attendance_feedback[attended_count]), SUM(attendance_feedback[registered_count]))

Confidence Uplift = AVERAGE(attendance_feedback[post_confidence_avg]) - AVERAGE(attendance_feedback[pre_confidence_avg])

Feedback Response Rate = DIVIDE(SUM(attendance_feedback[feedback_responses]), SUM(attendance_feedback[attended_count]))

Referral Rate = DIVIDE(SUM(attendance_feedback[referral_count]), SUM(attendance_feedback[attended_count]))

Readiness Completion Rate =
DIVIDE(
    COUNTROWS(FILTER(readiness_checklist, readiness_checklist[status] = "Complete")),
    COUNTROWS(readiness_checklist)
)
```

## Data Handling Note

The sample dataset is synthetic and de-identified. A production version should avoid storing unnecessary participant-level personal information and should aggregate reporting wherever possible.

