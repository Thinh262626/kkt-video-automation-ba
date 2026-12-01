---
status: accepted
date: 2026-10-23
decision-makers: Channel Owner, Business Analyst
---

# ADR-0001 Render animation as code in a headless browser and encode with ffmpeg

## Context and Problem Statement

The channel needs cut-paper animation with parallax, camera moves, lip-sync and subtitles, produced by one person with AI agents. How should the animation be made so that a change is cheap and the look stays consistent?

## Decision Drivers

* Changes must not require manual re-animation
* Consistent characters across episodes
* No paid software
* AI agents must be able to write and edit it

## Considered Options

* Timeline editor (manual keyframes)
* Template video app with stock characters
* Animation as code: canvas drawing functions rendered frame by frame in a headless browser, encoded with ffmpeg

## Decision Outcome

Chosen option: **animation as code**, because every scene is a function of time, so a change is an edit followed by a rebuild, and AI agents can read and write it.

### Consequences

* Good: one command rebuilds the episode; characters live in one shared library (FR-07).
* Good: the output format is exact and verifiable (1920×1080, 30 fps, H.264; TC-06).
* Bad: frame-by-frame rendering is slow; mitigated by contact-sheet previews (FR-08).
* Bad: scene code is copied between episodes; refactoring is in the backlog.
