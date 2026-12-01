# Stakeholder Analysis and RACI

| Field | Value |
|---|---|
| Version | 1.0 |
| Last updated | 2026-12-01 |
| Technique | Stakeholder register, power–interest grid, RACI (BABOK v3: Business Analysis Planning and Monitoring) |

## 1. Stakeholder register

| ID | Stakeholder | Role | Interests and needs | Influence | Interest | Engagement |
|---|---|---|---|---|---|---|
| SH-01 | Channel Owner | Sponsor, creative director, final approver of every episode | Regular output, a distinctive style, accurate history, audience growth | High | High | Approval gate per episode |
| SH-02 | Business Analyst | Elicits and specifies requirements, writes tickets, accepts releases | Clear scope, testable requirements, traceability | High | High | Owns this document set |
| SH-03 | AI agents (Claude Code as orchestrator, Antigravity as executor) | Write scripts, code, captions; render episodes | Precise tickets, reproducible commands | Low | n/a | Written tickets, review before publishing |
| SH-04 | Viewers (assumed: students and history fans; to be confirmed by audience data) | Watch, comment, share | Short, accurate, entertaining stories | Medium | High | Comments and metrics |
| SH-05 | Platforms (YouTube, TikTok) | Distribution, rules, APIs | Policy compliance, format rules, API terms | High | Low | Follow terms; official APIs only |
| SH-06 | Licensors of open assets (TTS voice data set, sound effects, fonts) | Licence holders | Attribution, licence terms | Low | Low | Licence register, attribution line |

## 2. Power–interest grid

```mermaid
quadrantChart
    title Stakeholder power and interest
    x-axis Low interest --> High interest
    y-axis Low power --> High power
    quadrant-1 Manage closely
    quadrant-2 Keep satisfied
    quadrant-3 Monitor
    quadrant-4 Keep informed
    Channel Owner: [0.92, 0.95]
    Business Analyst: [0.85, 0.8]
    Platforms: [0.2, 0.85]
    Viewers: [0.8, 0.45]
    Asset licensors: [0.15, 0.2]
```

## 3. RACI matrix

R = Responsible, A = Accountable, C = Consulted, I = Informed.

| Activity | Channel Owner | BA | AI agents |
|---|---|---|---|
| Business case and scope | A | R | – |
| Channel style and content standards | A/R | C | C |
| Requirements and backlog | C | A/R | C |
| Episode script and fact check | A | C | R |
| Voice approval | A/R | I | C |
| Pipeline implementation | I | A | R |
| Rendering and export | I | A | R |
| Publishing package | A | C | R |
| Publishing to platforms | A/R (Phase 1) · A (Phase 2) | C | R (Phase 2) |
| Performance report and content plan | A | R | C |

## 4. Communication plan

| Audience | What | Channel | When |
|---|---|---|---|
| Channel Owner | Episode ready for review, publishing package | Review page and notes in the knowledge base | Each episode |
| Channel Owner | Weekly performance report and recommendations | Generated report (Phase 2) | Weekly |
| AI agents | Tickets with acceptance criteria | Task brief | Each change |
| Viewers | Sources and dramatised lines | Video description | Each part |
