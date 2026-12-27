---
type: CommandRun
title: Himalaya message reads failed due malformed UID parsing
description: Cron email triage command extracted leading box-drawing characters from envelope IDs
resource: agentmemory://observation/obs_my0mak6j_4663f72b22a2
tags: ["Himalaya CLI", "email envelope parsing", "UID extraction", "commandrun"]
timestamp: 2026-12-23T21:00:53.803702+00:00
source: agentmemory
session_id: local-77fdd5c5849e9c665e94341a3eb7f88621b7ab9470b56351c82d67ee0eba74dc
importance: 4
confidence: 1
---
# Summary

The envelope listing matched relevant senders, but the awk field extraction left a leading box-drawing character in each UID. As a result, both himalaya message read calls failed before retrieving any content. The delimiter or trimming logic needs correction before retrying.

## Facts
- Command listed default-account envelopes and filtered for Tom Bills, AAA Insurance, Clark, and Snyk.
- awk split on ┆ produced UID values prefixed with │, specifically │370082 and │370073.
- Himalaya rejected both with "Invalid message UID".
- No message bodies were successfully read.

## Concepts
- Himalaya CLI
- email envelope parsing
- UID extraction

_Importance: 4 · Confidence: 1_
