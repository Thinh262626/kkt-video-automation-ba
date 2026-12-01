# Test Strategy and Defect Log

| Field | Value |
|---|---|
| Version | 1.0 |
| Last updated | 2026-12-01 |

## 1. Approach

| Level | What | How | Who |
|---|---|---|---|
| Build checks | Every build | The build prints mean WER, lines above 12 %, page errors and file size; a page error fails the build | Operator |
| Output measurement | Every episode | `ffprobe` for format, `ffmpeg ebur128` for loudness, duration per part | Operator |
| Content review | Every episode | Standards checklist (maps, costumes, citations, dramatisation flags) | Channel Owner |
| Acceptance | Every release | UAT cases in [11](11-uat-plan-and-test-cases.md) | Channel Owner with BA |
| Post-publication audit | Weekly | Compare calendar with what is live on both platforms | BA |

Phase 1 results are recorded from the Episode 1 and Episode 2 builds and from measurements of the Episode 1 output file on 1 Dec 2026. Phase 2 cases are written and will run at release 2.0 and 2.1.

## 2. Entry and exit criteria

| Release | Entry | Exit |
|---|---|---|
| Episode | Script cites source; voices approved | No page error; no line above 12 % WER; checklist complete; owner approval |
| 2.0 Publishing | Tokens authorised; calendar created | TC-15 to TC-18 pass; one full week published with no duplicate or over-length part |
| 2.1 Analytics | 7 days of snapshots | TC-19 to TC-21 pass; first weekly report reviewed by the owner |

## 3. Severity model

| Severity | Meaning |
|---|---|
| Critical | Wrong map or territory, licence breach, account at risk |
| High | Factual error published, or a format error that removes reach |
| Medium | Reach or consistency reduced (duplicate, missing platform, wrong pronunciation) |
| Low | Cosmetic (typo in a tag) |

## 4. Defect log

| ID | Defect | Severity | Found by | Root cause | Fix or action | Status |
|---|---|---|---|---|---|---|
| DEF-01 | Episode 2 parts 1 and 2 ran 3:09 and 3:03. Part 1 (3:10 after upload) was published on YouTube as a regular video and got 8 views, against 263–491 for Shorts | High | Publishing package review, then baseline report | Parts cut by chapter without a duration check | FR-15: validate ≤ 2:58 before export (CR-03). Re-cut and re-publish part 1 | Open |
| DEF-02 | Episode 1 part 2 uploaded twice on YouTube; views split 491 / 306 | Medium | Baseline report | No record of what was already uploaded | FR-18 calendar with platform ID; keep the better upload, unlist the other | Open |
| DEF-03 | Episodes 3 and 4 published on TikTok only | Medium | Baseline report | Publishing done per platform from memory | FR-18 calendar shows both platforms for each part | Open |
| DEF-04 | The narrator introduces himself as "Tyson"; the Vietnamese voice read the English spelling incorrectly | Medium | Build WER report | TTS reads letters with Vietnamese rules | Separate pronunciation text ("Tai Sơn") while the subtitle keeps "Tyson" (FR-01, FR-03) | Closed |
| DEF-05 | A title said the founder of Đại Cồ Việt was the first Vietnamese ruler to proclaim himself emperor; the record shows an earlier ruler did so in 544 | High | Fact check of the publishing package | Hook wording overstated a fact | Alternative title chosen; fact check added to the package checklist (FR-11) | Closed |
| DEF-06 | Hashtag misspelt on one TikTok post (Episode 3 part 1) | Low | Baseline report | Manual typing of tags | Tags pasted from the package only (FR-14); fix the caption | Open |

## 5. Lessons learned

1. The production pipeline worked; the failures moved downstream into manual publishing. Testing must follow the work to the platform, not stop at the exported file.
2. Platform rules (Shorts length) belong in the requirements as business rules, with an automated check, not as a note in a caption file.
3. A fact check must cover titles and hooks, not only the script body, because hooks are written to provoke.
