# Kiến Không Thức: Automated Video Pipeline · Business Analysis Case Study

End-to-end business analysis for a real YouTube and TikTok channel that retells Vietnamese history as short cut-paper animations. Phase 1, a production pipeline that turns a structured script into a finished video, is delivered and was used to publish four episodes. Phase 2, automated publishing and channel analytics, is specified and approved.

> **My role:** Business Analyst and Product Owner on a self-initiated channel. I ran discovery, set the content standards, wrote the requirements, directed AI agents (Claude Code, Antigravity) that built the pipeline, measured the channel and wrote the growth plan.
>
> **Timeline:** discovery 22 Oct 2026 → first episode 27 Oct → four episodes by 6 Nov → baseline report and Phase 2 approval on 1 Dec 2026.
>
> **Channel:** YouTube `@kienkhongthuc-vn` · TikTok `@kienkhongthuc.vn`

## The problem

An animated history short normally needs a writer, voice actors, an illustrator, an animator and an editor. A one-person channel cannot do that on a schedule. Once production was solved, a second problem appeared: manual publishing on two platforms broke the cadence and produced format errors, and nobody measured what worked.

## The solution

| Phase | Highlights | Status |
|---|---|---|
| 1 · Production | Structured script; four role voices from one open TTS voice with automatic pronunciation scoring; lip-sync and subtitles from the timeline; code-based cut-paper animation rendered at 1080p 30 fps; -14 LUFS mix; one-command rebuild; content standard for maps and costumes | Delivered |
| 2 · Distribution | Part cutter with a 2:58 limit; publishing calendar; YouTube upload through the Data API; TikTok drafts through the Content Posting API | Specified, release 2.0 |
| 2 · Insight | Daily metrics, append-only snapshots, weekly report, alerts | Specified, release 2.1 |

## In numbers

| Item | Count |
|---|---|
| Business requirements / business rules | 5 / 10 |
| Functional / non-functional requirements | 22 / 5 |
| Use cases / user stories / test cases | 4 / 21 / 21 |
| Defects logged | 6 (2 high) |
| Episodes and posts analysed | 4 episodes · 17 posts · 6,449 views |
| Running cost | 0 VND per month |

## Document map

| Phase | Document |
|---|---|
| 1. Initiation | [Project charter and business case](docs/01-initiation/01-project-charter-and-business-case.md) · [Stakeholders and RACI](docs/01-initiation/02-stakeholders-and-raci.md) |
| 2. Analysis | [Current state and process analysis](docs/02-analysis/03-current-state-and-process-analysis.md) · [Channel performance baseline](docs/02-analysis/04-channel-performance-baseline.md) |
| 3. Requirements | [BRD](docs/03-requirements/05-business-requirements-document.md) · [SRS](docs/03-requirements/06-software-requirements-specification.md) · [Use cases](docs/03-requirements/07-use-case-specifications.md) · [Backlog and user stories](docs/03-requirements/08-product-backlog-and-user-stories.md) |
| 4. Design | [Solution architecture and data model](docs/04-design/09-solution-architecture-and-data-model.md) · [Architecture decisions](docs/04-design/adr/) |
| 5. Testing | [Test strategy and defect log](docs/05-testing/10-test-strategy-and-defect-log.md) · [UAT plan and cases](docs/05-testing/11-uat-plan-and-test-cases.md) · [Traceability matrix](docs/05-testing/12-requirements-traceability-matrix.md) |
| 6. Release | [Release plan and roadmap](docs/06-release/13-release-plan-and-roadmap.md) · [Content and growth plan](docs/06-release/14-content-and-growth-plan.md) |
| 7. User guides | [Operator guide (English)](docs/07-user-guides/15-operator-guide-en.md) · [Hướng dẫn vận hành (Tiếng Việt)](docs/07-user-guides/16-huong-dan-van-hanh-vi.md) |
| Summary | [Project highlights and case stories](docs/08-summary/17-project-highlights-and-case-stories.md) |

Word versions of every document are in [`word/`](word/).

## How the work flowed

```mermaid
flowchart TB
    D[Discovery<br/>style samples, content standard] --> R[Requirements<br/>BRD, SRS, stories]
    R --> T[Tasks for AI agents]
    T --> B[Build and render]
    B --> A{Owner review<br/>standards checklist}
    A -- changes --> T
    A -- approved --> P[Publish]
    P --> M[Measure<br/>baseline report]
    M --> R
```

## Traceability as a gate

Every ID (BR, FR, NFR, UC, US, TC, DEF, CR, ADR) is defined once in [`traceability/requirements-register.csv`](traceability/requirements-register.csv). Running

```bash
npm run check
```

fails if a document cites an unknown ID, if a requirement has no business parent or if a delivered story has no test, and regenerates the [RTM](docs/05-testing/12-requirements-traceability-matrix.md). The same command blocks any commit that contains an API key or token pattern.

## Standards and techniques applied

| Area | Standard or technique |
|---|---|
| Business analysis approach | IIBA BABOK® Guide v3: planning, elicitation, requirements life-cycle management, strategy analysis, solution evaluation |
| Requirements specification | ISO/IEC/IEEE 29148:2018 SRS structure; ISO/IEC 25010 quality attributes |
| Prioritisation and stories | MoSCoW, INVEST user stories, Gherkin acceptance criteria, story mapping |
| Modelling | Process flows (As-Is / To-Be), UML use case and sequence diagrams, ERD, C4 model |
| Analysis | 5 Whys, gap analysis, baseline metrics analysis, experiment design |
| Design governance | Architecture Decision Records (ADR) |
| Quality and change control | RTM, UAT, defect severity model, change requests, go-live checklist |

---
Author: Lê Tần Thịnh · Business Analyst
