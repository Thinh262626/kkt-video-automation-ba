# Current-State and Process Analysis

| Field | Value |
|---|---|
| Version | 1.0 |
| Last updated | 2026-12-01 |
| Techniques | Document analysis, observation of the production runs, process modelling (As-Is / To-Be), root-cause analysis (5 Whys), gap analysis |

## 1. Elicitation sources

| ID | Source | What it gave |
|---|---|---|
| E-1 | Working sessions with the Channel Owner (22–23 Oct) | Style choice from four samples, narrator concept, content standards |
| E-2 | Content standard for characters, costumes and maps | Five non-negotiable rules, map and sovereignty rules |
| E-3 | Production runs of episodes 1 and 2 (build logs, review pages) | Step durations, pronunciation errors, manual hand-offs |
| E-4 | Publishing packages for episode 2 | Platform limits, the over-length warning, attribution rule |
| E-5 | Public channel pages on YouTube and TikTok (1 Dec) | Baseline metrics ([report](04-channel-performance-baseline.md)) |

## 2. Process A: producing an episode

### Conventional process (reference)

```mermaid
flowchart TB
    A[Research and script] --> B[Book voice actors and record]
    B --> C[Illustrate characters and backgrounds]
    C --> D[Animate in an editor]
    D --> E[Edit, sound design, subtitles]
    E --> F{Review}
    F -- changes --> B
    F -- changes --> D
    F -- approved --> G[Export]
```

Every change after recording or animation sends work back through manual crafts. For one person this means weeks per episode.

### Delivered process (Phase 1)

```mermaid
flowchart TB
    S[Script as structured data<br/>subtitle, pronunciation, pauses, sources] --> V[Generate role voices<br/>open TTS + pitch and formant shift]
    V --> Q{Speech-recognition check<br/>WER per line}
    Q -- too many errors --> V
    Q -- best take kept --> T[Timeline and lip-sync envelope]
    T --> X[Sound effects and -14 LUFS mix]
    T --> R[Render frames in headless browser<br/>shared character library]
    X --> M[Encode MP4]
    R --> M
    M --> C{Owner review<br/>standards checklist}
    C -- change the picture --> R
    C -- approved --> P[Publishing package<br/>titles, description, tags]
```

A change to the picture reruns only the render; approved voices are cached (NFR-03).

## 3. Process B: publishing and measuring

### As-Is (manual)

```mermaid
flowchart TB
    A[Episode approved] --> B[Parts trimmed and exported manually]
    B --> C[Upload each part in YouTube Studio]
    B --> D[Upload each part in the TikTok app]
    C --> E[Paste title, description, tags]
    D --> E
    E --> F[Check views in two apps, occasionally]
    F --> G[Choose the next topic by feel]
```

Observed failures on this path: an over-length part published as a regular video (DEF-01), a duplicate upload (DEF-02), episodes on one platform only (DEF-03), a hashtag typo (DEF-06), and no post since 6 November.

### To-Be (Phase 2)

```mermaid
flowchart TB
    A[Episode approved] --> B[Cut into parts ≤ 2:58<br/>duration validated]
    B --> C[Publishing calendar<br/>one row per part and platform]
    C --> D[YouTube Data API upload<br/>private or scheduled]
    C --> E[TikTok Content Posting API<br/>draft to creator inbox]
    D --> F[Owner releases or schedule fires]
    E --> G[Owner posts the draft in the app]
    F & G --> H[Calendar marks part live]
    H --> I[Daily metrics job]
    I --> J[(Append-only snapshots)]
    J --> K[Weekly report and alerts]
    K --> L[Owner picks next episode and hook]
    L --> A
```

## 4. Root cause: why did posting stop after 6 November? (5 Whys)

> Working hypothesis from the evidence above, to be confirmed with the Channel Owner in the Phase 2 kick-off.

1. Why did posting stop? Each part needed manual trimming, uploading and copy-pasting on two platforms.
2. Why was that a blocker? It took the owner's time on days without a production session, and errors appeared (over-length, duplicates).
3. Why were errors not caught? No step validated duration or recorded what was already uploaded.
4. Why was there no such step? Phase 1 scope ended at the exported MP4 and the publishing package.
5. Why did it end there? Publishing was assumed to be quick. The baseline data shows it is the step that breaks the cadence.

**Conclusion:** the bottleneck moved from production to distribution. Phase 2 targets distribution and measurement, not more production features.

## 5. Gap analysis

| Capability | Current state | Target state | Closed by |
|---|---|---|---|
| Script authoring | Structured file | Same | FR-01 (delivered) |
| Voices | Generated and checked automatically | Same | FR-02, FR-03 (delivered) |
| Animation and render | Code-based, one command | Same | FR-06, FR-07, FR-12 (delivered) |
| Accuracy | Standards and citations | Same | FR-10, FR-11 (delivered) |
| Part length | Trimmed by hand, no validation | Validated ≤ 2:58 before export | FR-15 |
| Upload | Manual in two apps | API upload and drafts | FR-16, FR-17 |
| Cross-platform status | Not tracked | Calendar with duplicate block | FR-18 |
| Metrics | Read by hand, not stored | Daily snapshots | FR-19, FR-20 |
| Decisions | By feel | Weekly report and alerts | FR-21, FR-22 |
