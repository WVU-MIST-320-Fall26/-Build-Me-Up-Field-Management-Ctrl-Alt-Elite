# Handoff Documentation: Build Me Up Field Management

**Project:** Field Operations & Change Management Portal
**Release:** v1.0.0 (final baseline)
**Prepared by:** Team Ctrl-Alt-Elite (Blayne Kuhn, Ryan Kirman, Jack McLaughlin, Katherine Kopp)
**Handoff date:** November 2026

This document hands the completed portal to the operations and support teams. It contains the system architecture, an operational runbook, and a user manual for each role. Project-management records (charter, scope, RACI, risks, metrics) are linked at the end.

---

## 1. Final Delivery Summary

| Item | Result |
|---|---|
| Feature issues delivered | 18 of 18 (6 epics) |
| Story points delivered | 105 of 105 across 3 sprints |
| Sprint 1: Foundation & Field Capture (Oct 12 – Oct 25) | 34 points, 6 issues |
| Sprint 2: Core Workflows (Oct 26 – Nov 8) | 37 points, 6 issues |
| Sprint 3: Drawings, Reporting & Integration (Nov 9 – Nov 22) | 34 points, 6 issues |
| Budget at completion | $560,000 |
| Deferred to Phase 2 | #22 Smart wearable geo-fencing, sirens and machinery lockout (CCB decision) |

### Deliverables against the Project Scope Statement

| PSS deliverable | Delivered by |
|---|---|
| 1. Mobile daily site logs and safety incident tracking | #6, #7, #13, #14 |
| 2. Real-time blueprint access with mobile markup | #8, #9 |
| 3. Digital change request submission for field teams | #10 |
| 4. PM dashboard to approve change orders and link them to the budget | #11, #12, #15, #16 |
| Platform, reporting, integration and compliance | #3, #4, #5, #17, #18, #19, #20 |

---

## 2. System Architecture

```mermaid
flowchart LR
    subgraph Field["Field users (iOS / Android / tablet)"]
        M["Mobile app<br/>site logs, incidents,<br/>change requests, blueprints"]
        L[("Offline store<br/>queued records")]
        M <--> L
    end
    subgraph Office["Office users (web)"]
        W["Web portal<br/>PM dashboard, approvals,<br/>reports, admin"]
    end
    subgraph Cloud["Cloud platform (#3)"]
        A["Identity & access<br/>SSO + MFA, project roles (#4)"]
        API["Application API"]
        S1["Projects & job sites (#5)"]
        S2["Site logs (#6)"]
        S3["Safety incidents & corrective actions (#13, #14)"]
        S4["Change requests, approvals & budget (#10, #11, #12)"]
        S5["Blueprints & revisions (#8, #9)"]
        S6["Dashboard, search & reports (#15, #17, #18)"]
        N["Notifications & activity feed (#16)"]
        AU[("Audit log<br/>append-only (#20)")]
        DB[("Project database")]
        FS[("File storage<br/>drawings & photos")]
        SY["Sync service (#7)"]
        INT["Accounting connector (#19)"]
    end
    ACC["Accounting system"]

    L -- "sync when online" --> SY --> API
    M --> A
    W --> A
    A --> API
    API --> S1 & S2 & S3 & S4 & S5 & S6
    S1 & S2 & S3 & S4 & S6 --> DB
    S5 --> FS
    S2 & S3 --> FS
    API --> N
    API --> AU
    S4 <--> INT <--> ACC
```

### Components

| Component | Purpose | Source issue |
|---|---|---|
| Cloud infrastructure | Hosting, environments (staging and production), backups | #3 |
| Identity & access | SSO login with MFA; users see only projects they are assigned to; role controls actions such as approving change orders | #4 |
| Projects & job sites | Project address, dates, milestones, team and roles; budget imported from CSV | #5 |
| Daily site logs | Weather, crew count, work completed, % progress per cost code | #6 |
| Offline mode & sync | Forms work with no signal; queued records sync on reconnect; conflicting edits are flagged, never overwritten | #7 |
| Blueprint viewer | PDF drawings with pinch-to-zoom; pins with photo and comment | #8 |
| Blueprint revision control | New revision supersedes the old sheet; recent viewers are notified; full revision history | #9 |
| Change requests | Field submission with photos and estimated cost and schedule impact; sequential number per project | #10 |
| Change order approval | Approve, Reject or Request Info; large changes routed to extra approvers; every decision recorded | #11 |
| Budget linking | Approval updates linked cost codes immediately; Original, Approved Changes, Revised Total and Pending columns | #12 |
| Safety incidents | Severity, location, photos, people and actions; submitted reports are locked and corrected by amendment | #13 |
| Corrective actions | Owner and due date per action; overdue actions escalate to the PM; incident cannot close with open actions | #14 |
| PM dashboard | Planned, earned and actual cost per cost code; variances over 10% (configurable) highlighted | #15 |
| Notifications & activity feed | In-app, email and push; comments and @mentions; optional daily digest | #16 |
| Global search | Keyword, date and person search across all record types, limited to the user's projects | #17 |
| Exportable reports | Change order, daily log and safety reports to PDF and Excel; weekly scheduled email | #18 |
| Accounting integration | Approved change orders to accounting within 15 minutes; actual costs imported nightly; failed syncs alert and can be retried | #19 |
| Audit trail & retention | Every create, edit, approve and delete logged with before/after values; audit entries cannot be edited; change orders and incidents are soft-delete only | #20 |

---

## 3. Operational Runbook

### 3.1 Ownership after handoff

| Area | Owner |
|---|---|
| Platform, security and integrations | Systems Architect role (Jack McLaughlin during the project) |
| Testing and release sign-off | QA Lead role |
| Requirements, training and user acceptance | Lead Business Analyst (Ryan Kirman) |
| Schedule, budget, risk and change control | Project Manager (Blayne Kuhn) |
| Production release approval | Executive Sponsor (Katherine Kopp), per RACI.md |

### 3.2 Releasing a change

1. Every change starts as a GitHub issue with a user story and acceptance criteria.
2. New scope requests go to the Change Control Board with an impact assessment (template: IMPACT_ASSESSMENT.md) before they enter a sprint.
3. Code is reviewed, merged and verified in staging (mobile changes on iOS and Android).
4. QA Lead signs off; the BA runs user acceptance scripts for user-facing changes.
5. Sponsor approves the production release; the release is tagged on GitHub.

### 3.3 Daily checks

| Check | Expected | If not |
|---|---|---|
| Accounting sync | Approved change orders appear in accounting within 15 minutes; nightly cost import completed | See 3.4 |
| Offline sync conflicts | Conflict queue reviewed each morning | Contact the record owners and resolve; never delete either version |
| Overdue corrective actions | Escalations reached the PM | Confirm notification settings for the action owner |
| Dashboard freshness | New field data shows within 5 minutes | Check the sync service and notifications |

### 3.4 Common incidents

| Symptom | Likely cause | Response |
|---|---|---|
| Field user says a log or incident "disappeared" | Record still queued on a device with no signal | Ask the user to reconnect and open the app; check the conflict queue |
| Change order approved but budget not updated | Budget link failed for a cost code | Reconcile the cost code on the dashboard against the change order; re-run the link; log a bug |
| Accounting sync failed alert | Accounting API unavailable or credential change | Retry from the alert; if still failing, export the approved change orders to CSV for finance (agreed fallback, risk R-02) |
| Blueprint slow or not loading on site | Large drawing file or weak signal | Confirm the cached copy and revision number on the device; compress oversized uploads |
| User can see the wrong project or cannot approve | Role or project assignment wrong | Correct the user's project role; the audit log shows who changed it |
| Suspected unauthorized access | Account compromise or misconfiguration | Disable the account, review the audit log, notify the Systems Architect and Sponsor |

### 3.5 Data and compliance

- Audit entries are permanent and cannot be edited by anyone, including Admins.
- Approved change orders and safety incident reports are soft-deleted only, so they stay available for disputes and safety recordkeeping.
- Submitted incident reports are locked; corrections are added as amendments.
- Access follows least privilege: users see only the projects they are assigned to.

---

## 4. User Manual

### 4.1 Field engineers and crews (mobile)

| Task | Steps |
|---|---|
| Submit a daily site log | Open the project → Daily Log → enter weather, crew count, work completed and % progress per cost code → Submit. The PM sees it within 5 minutes. |
| Report a safety incident or near-miss | Safety → New Report → choose severity, add location, photos, people involved and actions taken → Submit. Corrections are added later as amendments. |
| Submit a change request | Change Requests → New → describe the change, attach photos, enter estimated cost and schedule impact → Submit. Track its status on the same screen. |
| Mark up a blueprint | Drawings → open the sheet → pinch to zoom → drop a pin, add a photo and comment. Always check the revision number shown on the sheet. |
| Work without signal | Fill in forms as normal. Items wait in the queue and sync automatically when you reconnect. If you see a conflict warning, your version was kept for review, not lost. |

### 4.2 Project managers (web)

| Task | Steps |
|---|---|
| Set up a project | Projects → New → address, dates, milestones → import the budget CSV (invalid rows are listed) → add team members and roles. |
| Review a change order | Change Orders → open the request → Approve, Reject (reason required) or Request Info. Large changes route to extra approvers automatically. |
| Check the budget | Budget shows Original, Approved Changes, Revised Total and Pending for each cost code. Pending changes do not affect the Revised Total. |
| Watch for overruns | Dashboard → cost codes over the variance threshold are highlighted; compare planned, earned and actual cost. |
| Publish a new drawing revision | Drawings → upload the revision; the old sheet is superseded and recent viewers are notified. |
| Share status | Reports → filter by project and date → export to PDF or Excel, or schedule a weekly email. |

### 4.3 Safety officers

Assign corrective actions with an owner and due date from the incident record. Owners are notified; overdue actions escalate to the PM; an incident cannot be closed while actions remain open.

### 4.4 Finance and accounting

Approved change orders flow to the accounting system within 15 minutes and actual costs import nightly by cost code. Failed syncs raise an alert that can be retried; the CSV export is the fallback.

### 4.5 Administrators

Manage users, project assignments and roles. Use the audit trail to see who did what and when; entries cannot be edited or deleted.

---

## 5. Open Items and Phase 2

| Item | Status | Next step |
|---|---|---|
| #22 Smart wearables: crane geo-fencing, site sirens, machinery lockout, automated OSHA logging | Deferred to Phase 2 by the CCB | Scope as a separate plan-driven phase with hardware lead times, safety certification and legal review |
| Field adoption | Ongoing | Pilot with one crew, on-site training, track weekly submission rates (risk R-05) |

---

## 6. Project Records

| Document | Purpose |
|---|---|
| [README.md](README.md) | Project charter |
| [PSS.md](PSS.md) | Project scope statement |
| [RACI.md](RACI.md) | Responsibility matrix |
| [EPICS.md](EPICS.md) | Epics and issue mapping |
| [RISK_REGISTER.md](RISK_REGISTER.md) | Risk register |
| [IMPACT_ASSESSMENT.md](IMPACT_ASSESSMENT.md) | CCB impact assessment for the wearables request |
| [METRICS_EVM_REPORT.md](METRICS_EVM_REPORT.md) | Velocity, burn-up and earned value |
| [EXECUTIVE_STATUS_REPORT.md](EXECUTIVE_STATUS_REPORT.md) | Executive status report |
| [LESSONS_LEARNED.md](LESSONS_LEARNED.md) | Final lessons learned |
