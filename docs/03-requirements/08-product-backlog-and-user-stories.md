# Product Backlog and User Stories

| Field | Value |
|---|---|
| Version | 1.1 |
| Last updated | 2026-12-01 |
| Techniques | Story mapping, INVEST user stories, MoSCoW prioritisation, Gherkin acceptance criteria |

## 1. Story map

```mermaid
flowchart TB
    subgraph Write
      A1["US-01 structured script<br/>US-11 sources and dramatisation"]
    end
    subgraph Voice
      A2["US-02 role voices<br/>US-03 pronunciation check<br/>US-09 voice approval"]
    end
    subgraph Animate
      A3["US-04 lip-sync and subtitles<br/>US-07 shared characters<br/>US-08 preview frames"]
    end
    subgraph Finish
      A4["US-05 sound mix<br/>US-06 MP4 render<br/>US-10 standards check<br/>US-12 one-command rebuild"]
    end
    subgraph Publish
      A5["US-13 attribution<br/>US-14 publishing package<br/>US-15 part length<br/>US-16 YouTube upload<br/>US-17 TikTok draft<br/>US-18 calendar"]
    end
    subgraph Learn
      A6["US-19 metrics<br/>US-20 weekly report<br/>US-21 alerts"]
    end
    Write --> Voice --> Animate --> Finish --> Publish --> Learn
```

## 2. Epics

| Epic | Goal | Stories | Business req. |
|---|---|---|---|
| E1 Production | Script to approved MP4 without a team | US-01 to US-12 | BR-01, BR-02 |
| E2 Compliance | Correct credit and licence use | US-13 | BR-03 |
| E3 Distribution | Every part on both platforms, in format, on time | US-14 to US-18 | BR-04 |
| E4 Insight | Decisions from data | US-19 to US-21 | BR-05 |

## 3. Backlog

| ID | Story | MoSCoW | Release | Status |
|---|---|---|---|---|
| US-01 | As the **operator**, I want to write the script once in a structured file so that subtitles, voices and timing come from one source. | Must | 1.0 | Done |
| US-02 | As the **owner**, I want a distinct voice for every role without recording so that one person can voice a whole cast. | Must | 1.0 | Done |
| US-03 | As the **owner**, I want every line checked for pronunciation so that viewers do not hear wrong names. | Must | 1.0 | Done |
| US-04 | As a **viewer**, I want lips and subtitles to follow the voice so that the story is easy to follow with or without sound. | Must | 1.0 | Done |
| US-05 | As a **viewer**, I want a balanced sound mix so that effects never drown the voice. | Should | 1.0 | Done |
| US-06 | As the **operator**, I want an MP4 without opening a video editor so that rebuilds are cheap. | Must | 1.0 | Done |
| US-07 | As the **owner**, I want the same characters in every episode so that the channel looks consistent. | Should | 1.0 | Done |
| US-08 | As the **operator**, I want to preview a few frames so that I catch layout errors before a long render. | Should | 1.0 | Done |
| US-09 | As the **owner**, I want to choose each voice by listening so that the cast matches my taste. | Should | 1.0 | Done |
| US-10 | As the **owner**, I want costume and map errors caught before publishing so that the channel keeps viewers' trust. | Must | 1.0 | Done |
| US-11 | As a **viewer**, I want to see the source and what is dramatised so that I know what is history and what is storytelling. | Must | 1.0 | Done |
| US-12 | As the **operator**, I want one command to rebuild the episode so that the process does not depend on memory. | Must | 1.1 | Done |
| US-13 | As the **owner**, I want every licensed asset credited so that the channel never receives a claim. | Must | 1.0 | Done |
| US-14 | As the **owner**, I want ready-to-paste titles, descriptions and tags so that publishing takes minutes. | Must | 1.1 | Done |
| US-15 | As the **owner**, I want a part longer than the Shorts limit to be blocked so that it never loses the Shorts feed. | Must | 2.0 | To do |
| US-16 | As the **owner**, I want parts uploaded and scheduled on YouTube without opening Studio so that the cadence does not depend on my free time. | Must | 2.0 | To do |
| US-17 | As the **owner**, I want each TikTok part waiting as a draft so that I only tap Post. | Should | 2.0 | To do |
| US-18 | As the **owner**, I want to see which part is live on which platform so that nothing is missed or doubled. | Must | 2.0 | To do |
| US-19 | As the **BA**, I want metrics collected every day so that no one copies numbers by hand. | Must | 2.1 | To do |
| US-20 | As the **owner**, I want one weekly report that tells me what worked so that I choose the next episode with data. | Must | 2.1 | To do |
| US-21 | As the **owner**, I want a warning when the channel goes quiet or a format rule is broken so that I act the same day. | Should | 2.1 | To do |

## 4. Acceptance criteria (selected)

### US-03 Pronunciation check
```gherkin
Scenario: A line is regenerated until it is understood
  Given a line whose pronunciation text is "Mình là Tai Sơn"
  When the system generates takes for the narrator role
  Then each take is transcribed by speech recognition
  And generation stops when a take reaches a WER of 3% or less, or after six takes
  And the take with the lowest WER is kept

Scenario: A line that stays poor is reported
  Given the best take of a line has a WER above 12%
  When the build finishes
  Then the build summary lists that line ID with its WER
```

### US-12 One-command rebuild
```gherkin
Scenario: Picture-only rebuild
  Given approved voice lines exist for the episode
  When the operator runs the rebuild with the skip-voice option
  Then no voice line is regenerated
  And the sound mix and the MP4 are rebuilt
```

### US-15 Part length
```gherkin
Scenario: Over-length part is blocked
  Given a part of 3:09
  When the operator exports parts
  Then the export of that part is refused
  And the message names the part and the 2:58 limit
```

### US-16 YouTube upload
```gherkin
Scenario: Scheduled upload
  Given an approved part with a calendar slot on Friday at 19:00
  When the publishing job runs
  Then the part is uploaded with the package title, description and tags
  And its visibility is private with a publish time of Friday 19:00
  And the calendar row stores the YouTube video ID

Scenario: Duplicate is refused
  Given the calendar row for a part already has a YouTube video ID
  When the publishing job runs
  Then no upload is made for that part
```

### US-20 Weekly report
```gherkin
Scenario: Report after a full week
  Given at least seven daily snapshots exist
  When the report is generated on Monday
  Then it shows views at day 1, 7 and 28 for each part published in the last 28 days
  And it names the best and worst part of the week with their opening line
  And it compares parts published with the target of three per platform
```

### US-21 Alerts
```gherkin
Scenario: Quiet channel
  Given the last part went live 7 days ago
  When the daily job runs
  Then an alert "No post for 7 days" is raised
```

## 5. Definition of Done

- Acceptance criteria pass; the related test case is recorded in the [UAT](../05-testing/11-uat-plan-and-test-cases.md).
- The traceability check passes and the RTM is regenerated.
- No secret is in the repository (privacy check).
- The operator guide is updated when a command changes.
