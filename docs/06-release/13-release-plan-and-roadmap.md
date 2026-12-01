# Release Plan and Roadmap

| Field | Value |
|---|---|
| Version | 1.1 |
| Last updated | 2026-12-01 |

## 1. Roadmap

```mermaid
gantt
    title Releases
    dateFormat YYYY-MM-DD
    axisFormat %d %b
    section Phase 1 Production
    1.0 Pipeline and Episode 1        :done, r10, 2026-10-22, 2026-10-27
    1.1 Production PC, packages        :done, r11, 2026-10-24, 2026-10-30
    section Phase 2 Distribution
    Hygiene fixes (manual)             :active, hyg, 2026-12-01, 2026-12-07
    2.0 Part cutter, calendar, upload  :r20, 2026-12-02, 2026-12-15
    2.1 Metrics, report, alerts        :r21, 2026-12-10, 2026-12-22
    section Review
    4-week review of the growth plan   :rev, 2027-01-05, 2027-01-06
```

## 2. Release contents

| Release | Date | Contents | Requirements | Status |
|---|---|---|---|---|
| 1.0 | 27 Oct 2026 | Structured script, role voices with ASR check, timeline, sound mix, render, encoder, character library, voice approval, standards checklist, licence register | FR-01 to FR-11, FR-13 | Delivered |
| 1.1 | 30 Oct 2026 | Pipeline on the production PC with an installer; one-command rebuild; publishing package per part | FR-12, FR-14, CR-01 | Delivered |
| 2.0 | Target 15 Dec 2026 | Part cutter with 2:58 validation; SQLite calendar; YouTube upload (private or scheduled); TikTok inbox drafts | FR-15 to FR-18, CR-03 | Planned |
| 2.1 | Target 22 Dec 2026 | Daily metrics, snapshots, weekly report, alerts | FR-19 to FR-22, CR-02 | Planned |

## 3. Change requests

| ID | Request | Raised | Reason | Impact | Decision |
|---|---|---|---|---|---|
| CR-01 | Move the pipeline from the Mac to the Windows PC | 24 Oct | More disk and compute; the PC becomes the production machine | Installer script, path changes, rebuild test | Delivered in 1.1 |
| CR-02 | Add automated publishing and channel analytics | 1 Dec | Baseline report: cadence stopped, decisions by feel | New Phase 2 scope; OAuth set-up; new data store | Approved |
| CR-03 | Validate part length before export | 1 Dec | DEF-01: an over-length part lost the Shorts feed | New rule BRL-07; part cutter | Approved, in 2.0 |

## 4. Go-live checklist for 2.0

- [ ] Google Cloud project created by the owner; YouTube Data API enabled; OAuth consent screen set to the owner's account.
- [ ] TikTok developer app created; `video.upload` and `video.list` scopes requested.
- [ ] Tokens stored in the local secrets folder; privacy check passes on every repository.
- [ ] Calendar seeded with every part already live (from the baseline report), so duplicates are blocked from day one.
- [ ] TC-15 to TC-18 pass with a test part uploaded as private.
- [ ] Operator guide updated.

## 5. Rollback

Publishing jobs are separate from production. If a job misbehaves, disable the scheduled task and publish manually from the packages, as in Phase 1. Snapshots are insert-only, so a faulty collector run can be removed by date without touching earlier data.
