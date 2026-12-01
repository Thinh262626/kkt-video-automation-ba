---
status: proposed
date: 2026-12-01
decision-makers: Business Analyst
---

# ADR-0004 Store metrics as append-only snapshots in SQLite

## Context and Problem Statement

Platform pages show only the current total for each video. Trends (views at day 1, 7 and 28; week-over-week change) need history. Where and how should readings be kept?

## Decision Drivers

* Zero cost; runs on the production PC
* History that cannot be overwritten by mistake
* Easy to query for the weekly report and to export to a spreadsheet

## Considered Options

* Google Sheets as the store
* One CSV file per day
* SQLite file with an insert-only snapshot table

## Decision Outcome

Chosen option: **SQLite with insert-only snapshots** (one row per day, publication and metric). Reports are SQL queries; an export to Sheets can be added for sharing.

### Consequences

* Good: full history, simple backup (one file), no service limits.
* Good: the calendar and the snapshots live together, so reports can join publishing time with performance.
* Bad: not shared by default; the weekly report is the shared view.
