# Project Highlights and Case Stories

A one-page view of the business analysis outcomes. Every claim links to evidence in this repository.

## 1. Highlights

| Outcome | Evidence |
|---|---|
| A one-person channel produced **4 animated history episodes (17 posts)** in 11 days with no production team and **zero running cost** | [Charter](../01-initiation/01-project-charter-and-business-case.md) |
| Specified a production pipeline (**14 functional requirements delivered**) that turns a structured script into a 1080p MP4 with role voices, lip-sync, subtitles and a loudness-normalised mix | [SRS](../03-requirements/06-software-requirements-specification.md) |
| Made voice quality measurable: every line scored by speech recognition, **best of up to 6 takes**, mean word error rate about **7 %** | [ADR-0002](../04-design/adr/0002-offline-open-tts-with-speech-recognition-check.md) |
| Built a **public-data baseline** of 17 posts across two platforms and found the bottleneck had moved from production to distribution | [Baseline report](../02-analysis/04-channel-performance-baseline.md) |
| Traced **6 defects** to root causes, including an over-length upload that earned 8 views against 263–491 for Shorts | [Defect log](../05-testing/10-test-strategy-and-defect-log.md) |
| Specified **automated publishing and analytics** (8 requirements, 7 UAT cases) within the platforms' API restrictions | [SRS §3.2–3.3](../03-requirements/06-software-requirements-specification.md) · [ADR-0003](../04-design/adr/0003-publish-through-official-apis-with-human-release.md) |
| Turned the findings into an **8-week content and growth plan** with four measurable experiments | [Growth plan](../06-release/14-content-and-growth-plan.md) |
| Requirements traceability matrix generated from one register; the build fails on an orphan requirement or an untested delivered story | [RTM](../05-testing/12-requirements-traceability-matrix.md) |

## 2. Case stories (STAR)

### S1. Making a synthetic voice trustworthy
- **Situation:** Open Vietnamese TTS was the only affordable voice, but it misread names, and no one could listen to every line of every build.
- **Task:** Make pronunciation quality measurable and automatic.
- **Action:** Specified a check that transcribes each take with an offline recogniser and scores it by word error rate; up to six takes per line, best kept, lines above 12 % reported. Added a separate pronunciation field so subtitles stay correct while the voice reads a phonetic spelling.
- **Result:** Mean WER about 7 % with no manual listening pass; the narrator's name issue (DEF-04) closed without changing the subtitle.

### S2. The bottleneck moved
- **Situation:** Production worked, yet posting stopped after 6 November and views per episode were falling.
- **Task:** Find out why before adding features.
- **Action:** Collected public data for all 17 posts, decoded TikTok post times, compared formats and platforms, and ran a 5 Whys on the gap.
- **Result:** Found that distribution, not production, was the constraint: an over-length part lost the Shorts feed, one part was uploaded twice, two episodes never reached YouTube. This reframed Phase 2 around publishing and measurement (CR-02, CR-03).

### S3. Designing within platform rules
- **Situation:** The owner wanted fully automatic posting.
- **Task:** Automate without risking the accounts.
- **Action:** Checked the platform documentation: unverified YouTube API projects may be restricted to private uploads, and unaudited TikTok clients can only post privately. Rejected browser automation and third-party schedulers. Specified private or scheduled YouTube uploads, TikTok drafts to the creator inbox, and a human release step that also satisfies the approval rule.
- **Result:** A design that works on day one without an audit, with a clear path to full automation if volume grows (ADR-0003).

## 3. Delivery model

The Business Analyst also acted as Product Owner for a self-initiated channel. Implementation was delegated to AI agents (Claude Code as orchestrator, Antigravity as executor) through written tasks; the BA accepted each episode against the content standard and the acceptance criteria.
