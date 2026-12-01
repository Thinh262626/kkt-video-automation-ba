# Solution Architecture and Data Model

| Field | Value |
|---|---|
| Version | 1.1 |
| Last updated | 2026-12-01 |
| Notation | C4 model (context, container), UML sequence diagrams, entity-relationship diagram |

## 1. Quality goals

| Priority | Goal | Scenario |
|---|---|---|
| 1 | Accuracy and compliance | No published part contains a map, costume or licence error |
| 2 | Low effort per episode | A picture change is rebuilt with one command, without re-voicing |
| 3 | Cost | No paid service; free API quotas |
| 4 | Safety of accounts | No scripted control of platform websites; tokens never leave the PC |

## 2. Context (C4 level 1)

```mermaid
flowchart TB
    Owner([Channel Owner])
    Op([Operator: AI agents])
    P[Kiến Không Thức video pipeline]
    YT[(YouTube: Data API, Analytics API)]
    TT[(TikTok: Content Posting API, Display API)]
    V([Viewers])
    Owner -->|approve, release, read report| P
    Op -->|script, build, publish job| P
    P -->|upload, read metrics| YT
    P -->|draft to inbox, read metrics| TT
    YT --> V
    TT --> V
```

## 3. Containers (C4 level 2)

```mermaid
flowchart TB
    subgraph PC[Production PC]
      SCR[Script module<br/>structured scenes and lines]
      VOX[Voice module<br/>Piper TTS + pitch/formant shift<br/>sherpa-onnx ASR check]
      TLN[Timeline builder]
      SFX[Sound module<br/>cues, ducking, -14 LUFS]
      REN[Renderer<br/>Playwright Chromium canvas<br/>shared character library]
      ENC[ffmpeg encoder]
      CUT[Part cutter and duration validator]
      PUB[Publisher job]
      COL[Metrics collector job]
      DB[(SQLite: calendar and snapshots)]
      RPT[Report and alert generator]
      SEC[[Local secrets folder<br/>OAuth tokens]]
    end
    SCR --> VOX --> TLN
    TLN --> SFX --> ENC
    TLN --> REN --> ENC
    ENC --> CUT --> PUB
    PUB --> DB
    COL --> DB --> RPT
    PUB -.reads.-> SEC
    COL -.reads.-> SEC
    PUB --> YTAPI[[YouTube Data API]]
    PUB --> TTAPI[[TikTok Content Posting API]]
    COL --> YTA[[YouTube Data and Analytics APIs]]
    COL --> TTD[[TikTok Display API]]
```

Phase 1 containers (script to encoder) are delivered. The part cutter, publisher, collector, database and report are Phase 2.

## 4. Solution strategy

| Need | Approach | Decision |
|---|---|---|
| Animation without an animator or editor | Scenes, camera and characters are code drawn on a canvas, rendered frame by frame | ADR-0001 |
| Voices without actors or budget | One open TTS voice shifted per role; speech recognition rejects bad takes | ADR-0002 |
| Publishing without breaking platform terms | Official APIs only; private or scheduled YouTube uploads; TikTok drafts; human release | ADR-0003 |
| Metrics that can be trended | Append-only snapshots in one SQLite file | ADR-0004 |

## 5. Runtime views

### 5.1 Producing an episode

```mermaid
sequenceDiagram
    participant O as Operator
    participant V as Voice module
    participant A as ASR check
    participant R as Renderer
    participant F as ffmpeg
    O->>V: rebuild episode
    loop each line
      V->>V: synthesise take (role settings)
      V->>A: transcribe take
      A-->>V: WER
      Note over V: stop at WER ≤ 3% or 6 takes, keep best
    end
    V-->>O: timeline, mean WER, lines above 12%
    O->>R: render full
    loop each frame (30 fps)
      R->>R: draw(t) on 1920×1080 canvas
    end
    R->>F: frames + mix
    F-->>O: MP4, size, page errors
```

### 5.2 Publishing a part (Phase 2)

```mermaid
sequenceDiagram
    participant J as Publisher job
    participant D as SQLite calendar
    participant Y as YouTube Data API
    participant T as TikTok Content Posting API
    participant O as Channel Owner
    J->>D: parts due this week
    J->>J: duration ≤ 2:58? platform ID empty?
    J->>Y: videos.insert (resumable, private or publishAt)
    Y-->>J: video ID
    J->>T: upload to inbox (draft)
    T-->>J: publish ID
    J->>D: store IDs, status Awaiting release
    O->>Y: release (or schedule fires)
    O->>T: post draft in the app
```

### 5.3 Collecting metrics (Phase 2)

```mermaid
sequenceDiagram
    participant C as Collector (daily 06:00)
    participant Y as YouTube APIs
    participant T as TikTok Display API
    participant D as SQLite snapshots
    participant R as Report (Monday)
    C->>Y: videos.list statistics and reports.query per video
    C->>T: video/list counters
    C->>D: insert snapshot rows (never update)
    R->>D: aggregate day 1 / 7 / 28, week over week
    R-->>R: report file + alerts
```

## 6. Data model

```mermaid
erDiagram
    EPISODE ||--o{ PART : "is cut into"
    PART ||--o{ PUBLICATION : "is published as"
    PUBLICATION ||--o{ SNAPSHOT : "is measured by"
    EPISODE ||--o{ LINE : contains
    ROLE ||--o{ LINE : speaks
    EPISODE {
      int number
      string title
      string source "historical source cited"
      date approvedOn
    }
    PART {
      string id "E02-P1"
      int seconds "≤ 178"
      string hook "opening line"
      string file
    }
    PUBLICATION {
      string platform "youtube | tiktok"
      string platformVideoId "unique"
      datetime plannedAt
      datetime liveAt
      enum status "planned | awaiting_release | live | failed | manual"
    }
    SNAPSHOT {
      date day
      string metric "views | likes | comments | shares | avg_view_pct | subs_gained"
      float value
    }
    ROLE {
      string key "thuyetminh | tyson | ..."
      string voiceChoice "A | B | C"
      float pitchHz
    }
    LINE {
      string id "scene + index"
      string subtitle
      string pronunciation
      float wer
      float start
      float end
    }
```

### Data dictionary (excerpt)

| Entity.field | Type | Rule |
|---|---|---|
| PART.seconds | int | ≤ 178 (2:58), enforced before export (FR-15) |
| PUBLICATION.platformVideoId | string | Unique per platform; presence blocks a new upload (FR-18) |
| PUBLICATION.status | enum | planned → awaiting_release → live; failed after three retries |
| SNAPSHOT | row | Insert only; one row per day, publication and metric (FR-20) |
| LINE.wer | float 0–1 | Best take kept; > 0.12 reported (NFR-02) |

## 7. Cross-cutting concepts

- **Security:** OAuth 2.0 installed-app flow; refresh tokens in a local secrets folder outside every repository (NFR-04); least scopes: `youtube.upload`, `youtube.readonly`, `yt-analytics.readonly`, TikTok `video.upload`, `video.list`.
- **Quota:** a YouTube upload costs a large share of the daily allowance; three uploads a week and daily reads stay well inside 10,000 units (NFR-05).
- **Licensing:** the attribution line is generated into every package (BRL-06).
- **Time:** all scheduling in Vietnam time (UTC+7); the API receives UTC.

## 8. Risks and technical debt

| Item | Impact | Plan |
|---|---|---|
| Uploads from an unverified Google API project may be restricted to private | Owner must release each video | Design already releases by hand; apply for the audit if needed |
| TikTok unaudited clients cannot post publicly | No fully automatic TikTok posting | Inbox drafts; audit only if volume justifies it |
| Episode code is copied per episode | Drift between episodes | Extract shared scene helpers into the library (backlog) |
| Frame-by-frame render is slow on a laptop | Longer builds | Contact sheet first; render overnight |
