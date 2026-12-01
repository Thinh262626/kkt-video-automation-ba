# UAT Plan and Test Cases

| Field | Value |
|---|---|
| Version | 1.0 |
| Last updated | 2026-12-01 |
| Acceptor | Channel Owner |

## 1. Phase 1 test cases (production)

| ID | Story | Precondition | Steps | Expected | Evidence | Result |
|---|---|---|---|---|---|---|
| TC-01 | US-01 | Script file for Episode 1 | Run the voice step | Every line has role, subtitle and pronunciation text; build starts without a parse error | Episode 1 build log | Pass |
| TC-02 | US-02 | Four roles configured | Generate one line per role | Four distinct voices: narrator about 118 Hz, Tyson 128 Hz, Ngô Quyền 98 Hz, Lưu Hoằng Tháo 140 Hz | Voice approval page, role settings | Pass |
| TC-03 | US-03 | Episode 1 script | Run the voice step | No line above 12 % WER; mean about 7 % | Build summary | Pass |
| TC-04 | US-04 | Timeline built | Render a contact sheet at line boundaries | Subtitle changes and mouth movement match each line's start and end | Contact sheet | Pass |
| TC-05 | US-05 | Mix built | Measure the final MP4 with `ffmpeg -af ebur128` | Integrated loudness -14 LUFS ± 1 LU | Measured -14.1 LUFS (1 Dec 2026) | Pass |
| TC-06 | US-06 | Full render | Probe the MP4 with `ffprobe` | H.264 1920×1080 at 30 fps, AAC 48 kHz; build reports no page error | Measured: h264 1920×1080 30/1, aac 48000 Hz, 3:32.6 | Pass |
| TC-07 | US-07 | Character library | Print the character sheet | Every character in the episode appears, drawn by the shared library | Character sheet | Pass |
| TC-08 | US-08 | Episode code | Render a sheet at three timestamps | A tiled image with the three frames, no full render | Sheet image | Pass |
| TC-09 | US-09 | Three candidates per role | Open the approval page, pick, rebuild | Every candidate plays; the build uses the chosen option | Approval page, choice file | Pass |
| TC-10 | US-10 | Episode rendered | Complete the standards checklist | All items ticked (maps with Hoàng Sa and Trường Sa, period costumes) | Checklist in the episode notes | Pass |
| TC-11 | US-11 | Script and package | Inspect header and description | Source named; dramatised lines marked in script and description | Script header, package | Pass |
| TC-12 | US-12 | Approved voices exist | Run the rebuild with the skip-voice option | No voice regenerated; mix and MP4 rebuilt; runs on the PC with no paid service | Build log on the production PC | Pass |
| TC-13 | US-13 | Package for each part | Inspect descriptions | Voice data-set attribution present in every description | Episode 2 package | Pass |
| TC-14 | US-14 | Episode approved | Inspect the package | Two title options, description with sources and part links, tags, pinned comment for every part | Episode 2 package | Pass |

## 2. Phase 2 test cases (publishing and analytics)

| ID | Story | Precondition | Steps | Expected | Result |
|---|---|---|---|---|---|
| TC-15 | US-15 | A part of 3:09 and one of 2:50 | Run the export | 2:50 exported; 3:09 refused with a message naming the 2:58 limit | Planned |
| TC-16 | US-16 | Test part; calendar slot Friday 19:00 | Run the publisher | Upload is private with publish time Friday 19:00 (UTC sent correctly); title, description and tags match the package; no token or key in the repository | Planned |
| TC-17 | US-17 | TikTok authorised | Run the publisher | Draft appears in the TikTok inbox; caption available to paste | Planned |
| TC-18 | US-18 | Row already has a YouTube ID | Run the publisher again | No upload; row unchanged; duplicate alert raised | Planned |
| TC-19 | US-19 | Three live parts | Run the collector twice on two days | Two snapshot rows per metric per video; first-day rows unchanged; quota used is logged | Planned |
| TC-20 | US-20 | Seven days of snapshots | Generate the report | Day 1 / 7 / 28 views per part, week-over-week change, best and worst part with opening line, cadence against target | Planned |
| TC-21 | US-21 | Last post 7 days ago; one calendar part at 3:05 | Run the daily job | Two alerts: "No post for 7 days" and "Short over 2:58" | Planned |

## 3. Sign-off

| Release | Result | Signed by | Date |
|---|---|---|---|
| 1.0 / 1.1 Production | Accepted | Channel Owner | 30 Oct 2026 |
| 2.0 Publishing | Pending | | |
| 2.1 Analytics | Pending | | |
