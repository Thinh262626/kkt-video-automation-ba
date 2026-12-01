# Project Charter and Business Case

| Field | Value |
|---|---|
| Project | Kiến Không Thức: automated animated-history video pipeline |
| Document owner | Business Analyst |
| Sponsor | Channel Owner |
| Version | 1.1 |
| Status | Phase 1 delivered · Phase 2 approved (CR-02) |
| Last updated | 2026-12-01 |

> **About this document.** Phase 1 (production pipeline) was built between 22 and 30 October 2026 and used to publish four episodes. This charter records the business case as agreed, the results so far and the scope of Phase 2 (automated publishing and channel analytics), approved on 1 December 2026. Figures marked *target* have not been reached yet.

## 1. Background

*Kiến Không Thức* ("the ant who knows nothing") is a Vietnamese-language channel on YouTube and TikTok that retells Vietnamese history as short animated episodes in a cut-paper style. A recurring narrator character, *Tyson*, guides each story.

A conventional animated history short needs a scriptwriter, voice actors, an illustrator, an animator and an editor. For a one-person channel, that cost and lead time make a regular schedule impossible. The channel owner already had strong content and social-media experience but no animation team and no budget for paid voice or rendering services.

## 2. Problem statement

> A one-person channel cannot produce historically accurate animated episodes on a regular schedule with manual tools. Once episodes exist, publishing and performance tracking are still manual, so format errors reach the platforms and decisions about the next episode are not based on data.

Root causes found during discovery:

1. **Production is labour-bound.** Voice recording, animation and editing are separate manual crafts.
2. **Accuracy risk.** History content is judged on facts, costumes and maps. A single error (for example a map that omits national islands) damages trust.
3. **Platform rules are easy to break.** A Short longer than 3:00 is published as a regular video and loses the Shorts feed (observed, DEF-01).
4. **No measurement loop.** Views are read by hand from two apps; there is no record over time and no rule that turns results into the next content decision.

## 3. Business objectives

| ID | Objective | Measure | Target | Result to date |
|---|---|---|---|---|
| OBJ-1 | Produce episodes without a production team | People needed per episode | 1 (channel owner) plus AI agents | Met: 4 episodes, 1 person |
| OBJ-2 | Zero factual or sovereignty errors published | Errors found after publishing | 0 | 1 title claim caught before publishing (DEF-05) |
| OBJ-3 | Near-zero running cost | Monthly spend on tools and services | 0 VND | Met: open-source and free tiers only |
| OBJ-4 | Regular cadence on both platforms | Parts published per week per platform | 3 (*target*) | Not met: last post 6 Nov; YouTube missing episodes 3–4 |
| OBJ-5 | Decisions based on data | Weekly report produced and used | Every week (*target*) | Not started: Phase 2 |
| OBJ-6 | Audience growth | Followers on TikTok and YouTube | 1,000 TikTok · 500 YouTube by 28 Feb 2027 (*target*) | 11 TikTok · 9 YouTube (1 Dec 2026) |

## 4. Scope

### Phase 1: production pipeline (delivered)

- Structured script format with subtitle text, pronunciation text and pause marks.
- Voice generation for four roles from one open text-to-speech voice, with automatic pronunciation checking.
- Timeline, lip-sync envelope, subtitles, sound effects and loudness-normalised mix.
- Code-based cut-paper animation rendered in a headless browser and encoded to MP4.
- Shared character library, voice approval page, contact-sheet preview.
- Content standards for characters, costumes and maps, plus source citation rules.
- Publishing package for each part: title options, description, tags, pinned comment.

### Phase 2: publishing and analytics (approved, CR-02 and CR-03)

- Cut episodes into parts under the Shorts limit and validate duration before export.
- Upload to YouTube through the official Data API, with metadata and a schedule.
- Send parts to TikTok as drafts through the official Content Posting API.
- Publishing calendar with cross-platform status and duplicate blocking.
- Daily metrics collection, append-only storage, weekly report and alerts.

### Out of scope

- Paid voice, paid stock or paid advertising.
- Browser automation of YouTube Studio or the TikTok app (against platform terms; see ADR-0003).
- Monetisation set-up and sponsorship.
- Channels or languages other than the Vietnamese history series.

## 5. Options considered

| Option | Cost | Lead time per episode | Control over style and facts | Decision |
|---|---|---|---|---|
| A. Outsource animation | High per episode | Weeks | Low | Rejected |
| B. Template video apps with stock characters | Subscription | Days | Medium; generic look; licence limits on characters | Rejected |
| C. Code-defined animation and open TTS on one PC, built with AI coding agents | Near zero | Hours of compute plus review | Full | **Chosen** (ADR-0001, ADR-0002) |

## 6. Success criteria for Phase 2

1. Every part reaches both platforms within 48 hours of approval, with no duplicate and no over-length Short.
2. A weekly report is produced automatically and the next episode choice cites it.
3. No secret (OAuth token, API key) is stored in a repository.

## 7. Risks

| Risk | Likelihood | Impact | Response |
|---|---|---|---|
| YouTube uploads from an unverified API project may be restricted to private viewing | Medium | Medium | Upload as private or scheduled; owner releases. Apply for the compliance audit if volume grows (ADR-0003) |
| TikTok forces private visibility for unaudited API clients | High | Medium | Use draft-to-inbox mode; owner posts from the app (ADR-0003) |
| Generated voice mispronounces names | Medium | Medium | Pronunciation text field and speech-recognition check (FR-03) |
| A historical or map error is published | Low | High | Standards checklist and source citation (FR-10, FR-11) |
| Small sample makes metrics misleading | High | Medium | Treat early results as directional; review only after 4 weeks of steady posting |
| Single maintainer | High | Medium | Operator guide and one-command rebuild (FR-12) |

## 8. Milestones

| Date | Milestone |
|---|---|
| 22 Oct 2026 | Four visual style samples produced; discovery |
| 23 Oct 2026 | Channel style and content standards approved |
| 24 Oct 2026 | Pipeline moved to the production PC (CR-01) |
| 27 Oct 2026 | Episode 1 published on YouTube |
| 28 Oct 2026 | First TikTok post |
| 30 Oct 2026 | Episode 2 full version published |
| 6 Nov 2026 | Episode 4 part 2 on TikTok; last post to date |
| 1 Dec 2026 | Baseline performance report; Phase 2 approved (CR-02, CR-03) |
| Dec 2026 | Phase 2 release 2.0 (publishing), then 2.1 (analytics) |

## 9. Approval

| Role | Decision | Date |
|---|---|---|
| Channel Owner (sponsor) | Phase 1 accepted | 30 Oct 2026 |
| Channel Owner (sponsor) | Phase 2 approved | 1 Dec 2026 |
