# Final Lessons Learned: Build Me Up Field Management

**Team:** Ctrl-Alt-Elite (Blayne Kuhn, Project Manager · Ryan Kirman, Lead Business Analyst · Jack McLaughlin, Systems Architect & QA Lead · Katherine Kopp, Executive Sponsor)
**Course:** MIST 320, Fall 2026
**Scope:** Field Operations & Change Management Portal, three two-week sprints (Oct 12 – Nov 22, 2026)

This reflection closes out the project. It builds on the Sprint 1 retrospective (issue #21) and the Sprint 2 metrics report, and it supplies the themes for our final presentation.

---

## 1. Results at a Glance

| Measure | Result |
|---|---|
| Story points delivered | 105 of 105 (34 + 37 + 34) |
| Feature issues delivered | 18 of 18 across 6 epics |
| Velocity | 34 → 37 → 34; average 35 points per sprint |
| Earned value at end of Sprint 2 | SPI 1.014, CPI 1.014; EAC $552K against a $560K budget |
| Scope changes | 1 CCB request (smart wearables), rejected for this release and deferred to Phase 2 |

---

## 2. What Worked Well

- **Foundation first.** Building cloud infrastructure (#3), role-based access (#4) and project setup (#5) in Sprint 1 gave every later feature a stable base.
- **Value in the middle sprint.** Sprint 2 delivered the core business value: change order approval, budget linking and the real-time dashboard. By the midpoint, the sponsor could see the main objective working.
- **Clear roles.** The charter and RACI matrix made ownership of decisions, reviews and sign-offs clear from the start.
- **Change control that held.** Routing the wearables request through a formal CCB impact assessment protected scope, schedule and budget. Logging it as a deferred issue with no sprint and no points kept it visible without distorting our metrics.
- **One source of truth.** Issues, documentation and the project board lived in one repository.
- **Reliable commitments.** We sized each sprint close to our velocity and delivered every committed point.

## 3. Process Bottlenecks

- **The board lagged reality.** Cards were often moved at sprint closeout rather than as work happened, so the burn-up rose in steps at sprint boundaries and the board was a weak early-warning signal. Sprint 3 cards were still open on the board after the sprint's end date until closeout.
- **Ownership not recorded.** Issues had no assignees, so accountability and workload were understood verbally but not visible.
- **Front-loaded dependencies.** Infrastructure and authentication blocked the field features, so work bunched up late in Sprint 1.
- **One person, two critical roles.** The Systems Architect also served as QA Lead (risk R-06). WIP limits helped, but testing remained a single point of failure.
- **Highest risk left to last.** The accounting integration (#19), our riskiest item (R-02), sat in the final sprint, leaving little room to recover if the vendor API slipped.
- **Coordination.** Aligning around different class and work schedules slowed reviews and decisions.
- **Inconsistent dates across documents.** The charter, scope statement and sprint plan gave different go-live dates, which forced a sponsor decision late in the project.

## 4. Project Management Methodology

We ran a Scrum-style cadence (backlog, story points, two-week sprints, velocity) on a Kanban board with WIP limits, inside a predictive shell (charter, fixed budget, CCB, EVM reporting). That hybrid worked well for a fixed-budget project.

**Recommendation for a real-world rollout at Build Me Up:** a hybrid approach.

| Layer | Approach | Why it fits construction |
|---|---|---|
| Governance | Predictive: charter, phase gates, fixed budget, formal CCB, EVM reporting to the sponsor | Change orders are contractual money; sponsors need predictable cost and formal sign-off |
| Compliance | Release gates for audit trail, record retention and safety recordkeeping | OSHA injury and illness records and dispute evidence must be reliable before go-live |
| Software delivery | Agile: two-week sprints, backlog refined with field crews | Field needs (poor signal, rugged devices, mixed tech skills) only become clear once crews use the app |
| Rollout | Phased: one pilot crew → a region → company-wide | Active job sites cannot pause for a big-bang launch |
| Hardware (Phase 2 wearables) | Plan-driven with long-lead procurement and safety certification | Hardware lead times and machinery-control liability do not suit short iterations |

Pure Agile would not satisfy a fixed-budget sponsor who needs EVM and formal approvals. Pure Waterfall would lock in requirements before field crews had used the product.

## 5. GitHub Projects as an Enterprise PM Tool

### Where it excelled

- Issues, documentation, milestones and the board in one place, next to the work itself.
- Custom fields (Story Points, Sprint iteration) turned the board into a lightweight Scrum tool.
- Multiple views of the same data: a sprint-grouped table, a Kanban board with column definitions and WIP limits, and a milestone roadmap.
- Labels made epics easy to filter; Insights produced a burn-up chart with no setup.
- Free and familiar to developers, so adoption cost was near zero.

### Where it fell short, and our workarounds

| Limitation | Workaround |
|---|---|
| Burn-up counts issues, not story points | Calculated point-based progress ourselves in METRICS_EVM_REPORT.md |
| No cost, budget or EVM fields | EVM calculated by hand in Markdown |
| No risk register or change-control module | RISK_REGISTER.md, IMPACT_ASSESSMENT.md and a deferred backlog issue |
| WIP limits warn but do not block | Team discipline and stand-up checks |
| No timesheets, so no true actual cost | Actual cost assumed at two-thirds of budget per assignment guidance |
| Limited portfolio, dependency and resource views | Sequencing handled through sprint planning and conversation |

**Verdict:** excellent for a small delivery team; at enterprise scale it needs a portfolio or PPM layer for cost, risk, resourcing and compliance reporting.

## 6. Advice for Future Teams

1. Assign an owner to every issue at sprint planning.
2. Move cards as work happens, not at closeout; the board is only useful if it is current.
3. Route every new request through change control, even when the requester is senior.
4. Keep QA separate from a delivery role, or cross-train a backup tester early.
5. Pull your riskiest integration forward so you have time to recover.
6. Reconcile dates across the charter, scope statement and sprint plan before the first sprint.
7. Decide how you will measure actual cost before you start, so EVM reflects reality.
8. Write acceptance criteria you can check off, and check them off before closing the issue.
