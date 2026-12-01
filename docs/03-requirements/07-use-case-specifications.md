# Use Case Specifications

| Field | Value |
|---|---|
| Version | 1.0 |
| Last updated | 2026-12-01 |
| Format | Fully dressed use cases (UML 2.5 use case model; main success scenario, alternative and exception flows) |

## Use case diagram

```mermaid
flowchart LR
    Owner((Channel Owner))
    Op((Pipeline operator<br/>AI agent))
    YT[[YouTube]]
    TT[[TikTok]]
    Owner --- UC02([UC-02 Approve role voices])
    Op --- UC01([UC-01 Produce an episode])
    Owner --- UC01
    Op --- UC03([UC-03 Publish a part])
    Owner --- UC03
    UC03 --- YT
    UC03 --- TT
    Owner --- UC04([UC-04 Review weekly performance])
    UC04 --- YT
    UC04 --- TT
```

---

## UC-01: Produce an episode

| **Use Case ID:** | UC-01 |
| ---: | :--- |
| **Actor:** | **Primary:** Pipeline operator. **Secondary:** Channel Owner (approval) |
| **Description:** | Turns an approved script into a reviewed MP4 and a publishing package. |
| **Preconditions:** | 1. Script written in the structured format with source citation (BRL-03).<br>2. Voices approved for every role (UC-02). |
| **Postconditions:** | 1. Episode MP4 in the export folder.<br>2. Publishing package for every part.<br>3. Standards checklist completed. |
| **Priority:** | Must |
| **Frequency:** | One episode per week (*target*) |
| **Main Success Scenario:** | 1. Operator runs the rebuild command.<br>2. System generates each line with the role voice, checks it with speech recognition and keeps the best take.<br>3. System builds the timeline and mouth envelopes.<br>4. System places sound effects and mixes to -14 LUFS.<br>5. System renders frames and encodes the MP4, then reports duration, mean WER and page errors.<br>6. Operator renders a contact sheet and completes the standards checklist.<br>7. Channel Owner watches the episode and approves it.<br>8. Operator produces the publishing package for each part. |
| **Alternative Flows:** | **UC-01.AF.1: Picture-only change**: at step 1 the operator runs with the skip-voice option; steps 2–3 reuse approved lines.<br>**UC-01.AF.2: Single line re-voiced**: the operator forces one line ID; only that line is regenerated. |
| **Exception Flows:** | **UC-01.EF.1: Line above 12 % WER**: system lists the line; operator edits its pronunciation text and reruns that line.<br>**UC-01.EF.2: Page error during render**: system reports the error; the build is not accepted.<br>**UC-01.EF.3: Checklist item fails**: (map, costume, citation) episode returns to the operator; no package is produced. |
| **Business Rules:** | BRL-01, BRL-02, BRL-03, BRL-05, BRL-08 |
| **Traceability:** | FR-01 to FR-14, NFR-02, NFR-03, TC-01 to TC-14 |

---

## UC-02: Approve the voice of each role

| **Use Case ID:** | UC-02 |
| ---: | :--- |
| **Actor:** | **Primary:** Channel Owner |
| **Description:** | The owner chooses one of three generated voice candidates for each role. |
| **Preconditions:** | Role list and sample lines defined. |
| **Postconditions:** | Choice per role stored and used by every later build. |
| **Priority:** | Should |
| **Frequency:** | Once per new role |
| **Main Success Scenario:** | 1. System generates three candidates (A, B, C) per role with different pitch and tempo.<br>2. System builds an approval page with a player per candidate.<br>3. Owner listens and picks one per role.<br>4. Operator records the choice; the next build uses it. |
| **Alternative Flows:** | **UC-02.AF.1: None acceptable**: owner asks for new settings; return to step 1. |
| **Exception Flows:** | None |
| **Traceability:** | FR-09, TC-09 |

---

## UC-03: Publish a part to YouTube and TikTok (Phase 2)

| **Use Case ID:** | UC-03 |
| ---: | :--- |
| **Actor:** | **Primary:** Pipeline operator. **Secondary:** Channel Owner; YouTube; TikTok |
| **Description:** | Sends an approved part to both platforms through official APIs and records the result in the calendar. |
| **Preconditions:** | 1. Episode approved (BRL-08).<br>2. Part duration ≤ 2:58 (FR-15).<br>3. Owner has authorised the app on both platforms; tokens are in the local secrets folder. |
| **Postconditions:** | Calendar row for each platform holds the platform video ID and status. |
| **Priority:** | Must |
| **Frequency:** | 3 parts per week (*target*) |
| **Main Success Scenario:** | 1. Operator selects the parts for the week; system proposes slots from the calendar.<br>2. System validates duration and checks the calendar for an existing platform video ID.<br>3. System uploads to YouTube with metadata and either private visibility or a scheduled time.<br>4. System sends the part to the owner's TikTok inbox as a draft.<br>5. System stores both platform IDs and sets status "Awaiting release".<br>6. Owner releases the YouTube upload (or the schedule fires) and posts the TikTok draft with the prepared caption.<br>7. Next metrics run sees the public videos and sets status "Live". |
| **Alternative Flows:** | **UC-03.AF.1: YouTube only**: TikTok not authorised; step 4 is skipped and the row shows "Manual". |
| **Exception Flows:** | **UC-03.EF.1: Over-length part**: step 2 fails; nothing is uploaded; alert raised (FR-22).<br>**UC-03.EF.2: Duplicate**: step 2 finds an ID; upload refused.<br>**UC-03.EF.3: Quota exceeded or upload interrupted**: resumable upload retries with back-off; after three failures the row shows "Failed" with the error. |
| **Non-functional Requirements:** | **Security:** NFR-04. **Cost:** NFR-05. |
| **Business Rules:** | BRL-06, BRL-07, BRL-08, BRL-09, BRL-10 |
| **Traceability:** | FR-15 to FR-18, TC-15 to TC-18 |

---

## UC-04: Review weekly channel performance (Phase 2)

| **Use Case ID:** | UC-04 |
| ---: | :--- |
| **Actor:** | **Primary:** Channel Owner. **Secondary:** Business Analyst |
| **Description:** | The owner reads a generated weekly report and decides the next episode, hook and posting times. |
| **Preconditions:** | At least 7 days of snapshots. |
| **Postconditions:** | Decision recorded in the content plan with a reference to the report. |
| **Priority:** | Must |
| **Frequency:** | Weekly (Monday) |
| **Main Success Scenario:** | 1. Daily job stores snapshots (FR-19, FR-20).<br>2. On Monday the system generates the report (FR-21).<br>3. Owner reads cadence, best and worst parts and their opening lines.<br>4. BA proposes one experiment for the next week (hook, length, time).<br>5. Owner accepts; the content plan is updated. |
| **Alternative Flows:** | **UC-04.AF.1: Alert raised mid-week**: owner is notified at once (FR-22). |
| **Exception Flows:** | **UC-04.EF.1: Token expired**: collection fails for that platform; report marks the data as missing instead of showing zero. |
| **Traceability:** | FR-19 to FR-22, TC-19 to TC-21 |
