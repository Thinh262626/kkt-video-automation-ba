---
status: accepted
date: 2026-12-01
decision-makers: Channel Owner, Business Analyst
---

# ADR-0003 Publish only through official platform APIs with a human release step

## Context and Problem Statement

Manual publishing on two platforms caused over-length Shorts, a duplicate and a 25-day gap. How should uploads be automated without risking the accounts?

## Decision Drivers

* Platform terms and account safety
* Owner approval before anything is public (BRL-08)
* Known API restrictions: YouTube documentation states that uploads from unverified API projects may be restricted to private viewing until a compliance audit; TikTok states that unaudited Content Posting API clients can post only with private (SELF_ONLY) visibility

## Considered Options

* Browser automation of YouTube Studio and the TikTok web app
* Third-party scheduling service
* Official APIs: YouTube Data API upload as private or scheduled; TikTok Content Posting API upload to the creator's inbox as a draft

## Decision Outcome

Chosen option: **official APIs with a human release step**. Browser automation breaks platform terms and is fragile. A third-party service adds cost and gives a vendor access to the channel. The official route works within the restrictions because the owner releases each part anyway.

### Consequences

* Good: account-safe; works for unaudited projects; keeps BRL-08 by design.
* Good: the calendar records platform IDs, which blocks duplicates (FR-18).
* Bad: TikTok still needs one tap per part in the app.
* Neutral: if volume grows, apply for the YouTube compliance audit and the TikTok audit to allow direct public posting.
