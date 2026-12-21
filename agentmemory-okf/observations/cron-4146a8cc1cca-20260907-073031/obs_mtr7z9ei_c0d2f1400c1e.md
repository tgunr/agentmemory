---
type: CommandRun
title: Verify himalaya date filter semantics with "after 2026-09-04"
description: Testing whether after/before date filters are inclusive or exclusive in envelope list
resource: agentmemory://observation/obs_mtr7z9ei_c0d2f1400c1e
tags: ["himalaya email CLI", "IMAP date filtering", "envelope list query", "date range semantics", "commandrun"]
timestamp: 2026-09-07T12:31:27.060494+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260907_073031
importance: 4
confidence: 1
---
# Summary

Ran a himalaya envelope list query with "after 2026-09-04" to confirm the inclusive/exclusive behavior of IMAP date filters. The query returned 12 envelope rows, supporting that "after 2026-09-04" selects messages from Sep 5 onward while "before <date>" excludes the given date. This clarifies how to build accurate date-range queries for the mailbox.

## Facts
- Command tested: himalaya envelope list --account default "after 2026-09-04"
- Output had 19 non-IMAP-warning lines total, 12 of which were envelope table rows (lines starting with |)
- Prior observation: zero envelope items between Aug 25 and Sep 5, implying "before <date>" is strictly before and excludes that date
- himalaya docs state "before <date>" means strictly before the date
- "after 2026-09-04" returned 12 envelopes, consistent with all items >= Sep 5 (next day onward)
- First exploratory query used "before 2026-09-07", which begins from before Sep 6 inclusive

## Concepts
- himalaya email CLI
- IMAP date filtering
- envelope list query
- date range semantics

_Importance: 4 · Confidence: 1_
