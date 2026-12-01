# Channel Performance Baseline

| Field | Value |
|---|---|
| Version | 1.0 |
| Data collected | 1 Dec 2026, from public channel pages |
| Scope | All posts since launch (27 Oct 2026) |
| Limitations | Public counters only (views, likes, followers). Retention, click-through rate, traffic sources and audience demographics need owner access to YouTube Studio and TikTok analytics and are **not** included. 17 posts in total: findings are directional, not statistically significant |

## 1. Summary

| Platform | Followers | Posts | Total views | Median views per post | Last post |
|---|---|---|---|---|---|
| TikTok | 11 | 11 | 5,230 | 418 | 6 Nov 2026 |
| YouTube | 9 | 6 (3 Shorts, 3 regular videos) | 1,219 | 188 | 30 Oct 2026 |

Days since the last post on 1 Dec 2026: **25** (TikTok) and **32** (YouTube).

## 2. TikTok posts

| Episode | Part | Published | Views |
|---|---|---|---|
| 1 · Ngô Quyền, Bạch Đằng 938 | 1 | 28 Oct 00:23 | 597 |
| 1 | 2 | 28 Oct 10:08 | 1,045 |
| 1 | 3 | 28 Oct 22:55 | 605 |
| 2 · Đinh Bộ Lĩnh, the twelve warlords | 1 | 29 Oct 14:32 | 604 |
| 2 | 2 | 30 Oct 10:10 | 595 |
| 2 | 3 | 30 Oct 21:01 | 385 |
| 3 · Lê Hoàn, Chi Lăng 981 | 1 | 31 Oct 19:02 | 342 |
| 3 | 2 | 1 Nov 18:14 | 418 |
| 3 | 3 | 3 Nov 09:15 | 378 |
| 4 · Lý Công Uẩn, the move to Thăng Long | 1 | 5 Nov 16:58 | 131 |
| 4 | 2 | 6 Nov 07:44 | 130 |

Times are Vietnam time (UTC+7), decoded from post IDs.

## 3. YouTube posts

| Video | Format | Length | Published (Vietnam time) | Views | Likes |
|---|---|---|---|---|---|
| Episode 1 part 1 | Short | 2:25 | 28 Oct 12:27 | 263 | 1 |
| Episode 1 part 2 | Short | 2:46 | 28 Oct 16:00 | 491 | 1 |
| Episode 1 part 2 (second upload) | Short | 2:50 | 28 Oct 19:00 | 306 | 5 |
| Episode 1 full | Regular | 3:49 | 27 Oct 20:00 | 113 | 4 |
| Episode 2 part 1 | Regular (over the Shorts limit) | 3:10 | 29 Oct 12:00 | 8 | 1 |
| Episode 2 full | Regular | 8:20 | 30 Oct 20:00 | 38 | 0 |

## 4. Findings

```mermaid
xychart-beta
    title "TikTok: average views per part, by episode"
    x-axis ["Ep 1", "Ep 2", "Ep 3", "Ep 4"]
    y-axis "Views" 0 --> 800
    bar [749, 528, 379, 131]
```

| # | Finding | Evidence | Implication |
|---|---|---|---|
| F1 | **Shorts outperform regular uploads on YouTube by about 7 times.** | Shorts average 353 views (263–491); regular videos average 53 (8–113) | Lead with Shorts; use full episodes as a playlist, not the main format |
| F2 | **An over-length part lost the Shorts feed.** | Episode 2 part 1 at 3:10 became a regular video and got 8 views, against 263–491 for Shorts | Validate ≤ 2:58 before export (FR-15, DEF-01) |
| F3 | **Average views per episode fall with each new episode on TikTok.** | 749 → 528 → 379 → 131 | The early lift did not carry over. Test hooks, topics and posting times before scaling volume |
| F4 | **Part 2 of episode 1 is the best post on both platforms.** | TikTok 1,045; YouTube 491 | Study its opening (hook) and reuse the pattern |
| F5 | **YouTube is behind TikTok.** | Episodes 3 and 4 exist only on TikTok | Cross-platform calendar (FR-18, DEF-03) |
| F6 | **A duplicate upload split the views.** | Episode 1 part 2 uploaded twice (491 and 306) | Duplicate block in the calendar (DEF-02) |
| F7 | **The cadence stopped.** | No post for 25–32 days | Root cause is distribution effort ([analysis](03-current-state-and-process-analysis.md)); the algorithm also stops testing an inactive account |
| F8 | **Positioning is unclear.** | Channel description says "decoding the nature of everything" but every post is Vietnamese history; the series is titled "Sử Việt Kiêu Hùng" on TikTok | Align channel name, description and series name to one promise |
| F9 | **Follower conversion is low.** | 5,230 TikTok views → 11 followers (0.2 %) | Add a series promise and a clear "follow for part 2" call to action; pin a series playlist |

## 5. Data needed from the owner (next step)

1. YouTube Studio export for the channel: views, average percentage viewed, click-through rate, traffic sources, audience age and gender.
2. TikTok analytics export: average watch time, full-watch rate, traffic sources (For You, profile, search), follower gains per post.
3. Confirmation of which posting times were deliberate.

These fill the gaps in section 1 and become the first rows of the metrics store (FR-20).
