# Software Requirements Specification

## For the Kiến Không Thức Video Pipeline

| Version | Date | Author | Change |
|---|---|---|---|
| 1.0 | 2026-10-23 | Business Analyst | Production pipeline baseline |
| 1.1 | 2026-10-24 | Business Analyst | Production PC set-up (CR-01) |
| 1.2 | 2026-12-01 | Business Analyst | Publishing, analytics and part-length validation (CR-02, CR-03) |

Structure conforms to the SRS outline of ISO/IEC/IEEE 29148:2018. Quality attributes are classified per ISO/IEC 25010.

---

## 1. Introduction

### 1.1 Purpose
Specifies the software requirements of the pipeline that turns an episode script into published, measured videos. Readers: the Channel Owner (acceptance), AI coding agents (implementation), future maintainers.

### 1.2 Product scope
Phase 1 (delivered): script → voices → timeline → sound → render → MP4 → publishing package. Phase 2 (approved): part cutting, API publishing, calendar, metrics, report, alerts.

### 1.3 Definitions

| Term | Meaning |
|---|---|
| Episode | One historical story, rendered as a full video |
| Part | A segment of an episode published as a Short (≤ 2:58) |
| Role | A speaking character: narrator, Tyson, historical figures |
| Take | One generated recording of a line |
| WER | Word error rate between the intended text and what speech recognition hears |
| LUFS | Loudness unit relative to full scale; platforms normalise near -14 |
| Publishing package | Title options, description, tags and pinned comment for a part |
| Snapshot | One stored reading of a metric for one video on one date |

## 2. Overall description

### 2.1 Product perspective

```mermaid
flowchart TB
    SC[Script file] --> VO[Voice generation and check]
    VO --> TL[Timeline]
    TL --> SFX[Sound mix]
    TL --> RD[Renderer]
    SFX --> ENC[Encoder]
    RD --> ENC
    ENC --> MP4[(Episode MP4)]
    MP4 --> CUT[Part cutter]
    CUT --> CAL[Publishing calendar]
    CAL --> YT[[YouTube Data API]]
    CAL --> TT[[TikTok Content Posting API]]
    YT & TT --> MET[Metrics collector]
    MET --> DB[(Snapshots)]
    DB --> REP[Weekly report and alerts]
```

### 2.2 User classes

| User | Uses | Frequency |
|---|---|---|
| Channel Owner | Approves voices and episodes, releases uploads, reads the report | Per episode; weekly |
| AI agent operator | Runs builds, writes packages, maintains code | Per episode |

### 2.3 Operating environment
Windows 10/11 PC; Python 3.12; Chromium through Playwright; ffmpeg. Phase 2 jobs run on the same PC through the Windows Task Scheduler.

### 2.4 Constraints
Open-licence assets only (BR-03); official APIs only (BRL-09); free API quotas (NFR-05).

## 3. Functional requirements

### 3.1 Production (Phase 1, delivered)

| ID | Requirement | Acceptance |
|---|---|---|
| FR-01 | The system shall read the script as structured data: scenes, each with lines of (role, subtitle text, pronunciation text). A vertical bar marks a breath pause. | TC-01 |
| FR-02 | The system shall generate each role's voice from one open TTS base voice, applying the role's pitch, formant and tempo settings. | TC-02 |
| FR-03 | For each line, the system shall transcribe the take with speech recognition, compute WER against the pronunciation text, generate up to six takes, stop early at WER ≤ 3 % and keep the best. | TC-03 |
| FR-04 | The system shall build the timeline from measured line durations, scene padding and pauses, and store a per-frame mouth envelope for each line. | TC-04 |
| FR-05 | The system shall place sound effects at timeline cues, lower the background under speech and normalise the mix to -14 LUFS. | TC-05 |
| FR-06 | The system shall render 1920×1080 frames at 30 fps in a headless browser and encode H.264 video with AAC audio, fast-start enabled, reporting any page error. | TC-06 |
| FR-07 | Characters shall be defined once in a shared library and referenced by every scene. | TC-07 |
| FR-08 | The system shall render a contact sheet of given timestamps without a full render. | TC-08 |
| FR-09 | The system shall build an approval page with every voice candidate per role and store the chosen option per role. | TC-09 |
| FR-10 | Each episode shall pass the character, costume and map checklist before approval (BRL-01, BRL-02). | TC-10 |
| FR-11 | Each script shall cite its source in the header and flag dramatised lines; the description repeats both (BRL-03). | TC-11 |
| FR-12 | One command shall rebuild an episode end to end; an option shall reuse approved voices and rebuild sound and picture only. | TC-12 |
| FR-13 | Every asset shall be listed in a licence register; the voice attribution line shall be added to every description (BRL-06). | TC-13 |
| FR-14 | For every part, the system shall produce a publishing package: two title options, description with sources and links to adjacent parts, tags, pinned comment. | TC-14 |

### 3.2 Publishing (Phase 2, planned)

| ID | Requirement | Acceptance |
|---|---|---|
| FR-15 | The system shall cut an episode into parts at chapter boundaries, each no longer than 2:58, and refuse to export a part that exceeds it (BRL-07). | TC-15 |
| FR-16 | The system shall upload each part to YouTube through the Data API (resumable upload) with title, description, tags, category, language, playlist and visibility "private" or a scheduled publish time. The Channel Owner releases private uploads (BRL-08). | TC-16 |
| FR-17 | The system shall send each part to the owner's TikTok inbox as a draft through the Content Posting API upload mode, with the caption ready to paste. | TC-17 |
| FR-18 | The system shall keep a publishing calendar with one row per part and platform (planned time, status, platform video ID) and refuse to upload a part that already has a platform video ID. | TC-18 |

### 3.3 Analytics (Phase 2, planned)

| ID | Requirement | Acceptance |
|---|---|---|
| FR-19 | A daily job shall collect, for every published video: views, likes, comments, shares (where available); and, with the owner's authorisation, YouTube Analytics metrics (average view percentage, average view duration, subscribers gained, traffic source) and TikTok video counters. | TC-19 |
| FR-20 | Each reading shall be stored as an append-only snapshot (date, platform, video ID, metric, value). Earlier snapshots are never updated. | TC-19 |
| FR-21 | A weekly report shall show, per episode and part: views at day 1, 7 and 28; change from the previous week; best and worst part with their opening line; cadence achieved against target. | TC-20 |
| FR-22 | The system shall raise an alert when no part has been published for 7 days, when a Short in the calendar exceeds 2:58, or when an upload would duplicate a part. | TC-21 |

## 4. Non-functional requirements

| ID | ISO/IEC 25010 characteristic | Requirement | Verification |
|---|---|---|---|
| NFR-01 | Portability, cost | Production runs on one personal computer with no paid service. | TC-12 |
| NFR-02 | Functional correctness | Mean WER of generated speech ≤ 7 %; no line above 12 %. | TC-03 |
| NFR-03 | Reliability, efficiency | Rebuilds are reproducible; a voice line is regenerated only when its role, text or voice settings change. | TC-12 |
| NFR-04 | Security | OAuth client files, refresh tokens and API keys live in a local secrets folder outside any repository; the repository privacy check rejects key patterns. | TC-16 |
| NFR-05 | Compatibility, cost | Daily API usage stays inside the default free quota of each platform (YouTube Data API 10,000 units per day). | TC-19 |

## 5. External interfaces

| Interface | Direction | Notes |
|---|---|---|
| Piper TTS (voice `vi_VN-vais1000-medium`) | Local library | CC BY 4.0; attribution required |
| sherpa-onnx Zipformer Vietnamese ASR | Local library | Pronunciation check |
| Playwright Chromium | Local | Frame rendering |
| ffmpeg | Local | Encoding, loudness, duration probe |
| YouTube Data API v3 (`videos.insert`, `videos.list`, `playlistItems.insert`) | Outbound, OAuth 2.0 | Phase 2 |
| YouTube Analytics API (`reports.query`) | Outbound, OAuth 2.0 | Phase 2 |
| TikTok Content Posting API (upload to inbox) and Display API (`video/list`) | Outbound, OAuth 2.0 | Phase 2; unaudited clients cannot post publicly |

## 6. Data requirements

See the [data model](../04-design/09-solution-architecture-and-data-model.md#6-data-model).

## 7. Verification matrix

| Method | Requirements | Where |
|---|---|---|
| Measurement on the output file | FR-05, FR-06, NFR-02 | ffprobe, ffmpeg ebur128, build log |
| Inspection and review | FR-07, FR-09, FR-10, FR-11, FR-13, FR-14 | Character sheet, approval page, checklist, package |
| Demonstration | FR-01 to FR-04, FR-08, FR-12, NFR-01, NFR-03 | Build runs |
| Test (Phase 2) | FR-15 to FR-22, NFR-04, NFR-05 | [UAT](../05-testing/11-uat-plan-and-test-cases.md) |
