# Business Requirements Document (BRD)

| Version | Date | Author | Change |
|---|---|---|---|
| 1.0 | 2026-10-23 | Business Analyst | Baseline for the production pipeline (Phase 1) |
| 1.1 | 2026-12-01 | Business Analyst | Publishing and analytics added (CR-02, CR-03) |

## 1. Purpose

States what the channel business needs from the solution, independent of technology. Functional detail is in the [SRS](06-software-requirements-specification.md).

## 2. Business requirements

| ID | Requirement | Rationale | Priority | Success measure | Status |
|---|---|---|---|---|---|
| BR-01 | Produce a publish-ready animated history episode with minimal manual effort | One person must run the channel | Must | One person plus AI agents per episode; picture changes need no re-recording | Delivered |
| BR-02 | Guarantee historical accuracy and sovereignty-compliant maps in every episode | Trust is the channel's main asset; maps are a legal and reputational duty | Must | Zero factual or map errors after publishing | Delivered |
| BR-03 | Keep running cost near zero and every asset licence-compliant | No budget; a strike or takedown would end the channel | Must | 0 VND per month; every asset in the licence register | Delivered |
| BR-04 | Publish on a fixed cadence on YouTube and TikTok in the correct format for each platform | Platforms reward consistency; format errors lose reach | Must | 3 parts per week per platform; no over-length Short; no duplicate | Planned |
| BR-05 | Measure channel performance and feed the results into the content plan | Decisions were made by feel; views were falling | Must | A weekly report exists and the next episode choice refers to it | Planned |

## 3. Business rules

| ID | Rule | Source |
|---|---|---|
| BRL-01 | Every map of Vietnam shows the Hoàng Sa and Trường Sa archipelagos as Vietnamese territory. | Content standard, E-2 |
| BRL-02 | Characters wear costumes of their own period; no anachronistic dress or weapons. | Content standard, E-2 |
| BRL-03 | Every script names its historical source; invented dialogue is marked as dramatised. | E-1 |
| BRL-04 | Disputed interpretations follow the channel's stated position, and the description says so. | Content standard, E-2 |
| BRL-05 | The exported video contains no background music; music is added at publishing from licensed platform libraries. | E-1 |
| BRL-06 | Every description that uses the generated voice carries the voice data-set attribution (CC BY 4.0). | Licence, E-4 |
| BRL-07 | A Short must be no longer than 2:58 (platform limit 3:00, with margin). | Platform rule, E-4 |
| BRL-08 | The Channel Owner approves every episode before any upload. | E-1 |
| BRL-09 | Publishing uses only the platforms' official APIs or apps; no scripted control of web pages. | Platform terms |
| BRL-10 | No API key or OAuth token is stored in a shared folder or repository. | Security |

## 4. Stakeholder needs mapped to requirements

| Stakeholder | Need | Requirements |
|---|---|---|
| Channel Owner | Regular output, own style, accurate history, growth | BR-01, BR-02, BR-04, BR-05 |
| Viewers | Short, accurate, entertaining episodes; sources | BR-02, BR-04 |
| Platforms | Policy and format compliance | BR-03, BR-04 |
| Asset licensors | Attribution | BR-03 |

## 5. Assumptions and constraints

- One production PC (Windows) with Python, a headless browser and ffmpeg. No GPU required.
- Vietnamese text-to-speech quality is limited; pronunciation must be checked automatically.
- Platform APIs impose quotas and may restrict visibility for unaudited applications (see ADR-0003).
- Public metrics are available without login; detailed analytics require the owner's authorisation.

## 6. Out of scope

Paid tools, advertising, sponsorship, monetisation set-up, other languages, browser automation of platform websites.
