---
type: CommandRun
title: himalaya envelope list from anker returned empty
description: Query for emails from sender "anker" yielded no matching envelopes
resource: agentmemory://observation/obs_mtk884cw_d773c2a43d18
tags: ["himalaya CLI", "IMAP envelope search", "commandrun"]
timestamp: 2026-09-02T15:03:57.195612+00:00
source: agentmemory
session_id: 20260902_100255_142a07
importance: 2
confidence: 1
---
# Summary

Ran himalaya to list envelopes from sender "anker" on the default account; command succeeded but returned zero matching emails. IMAP codec warnings appeared but did not affect results.

## Facts
- Command: himalaya envelope list --account default from anker
- Exit code 0, no error
- Result table empty (header row only, no envelopes)
- IMAP warnings about missing UNSEEN OK untagged response and HIGHESTMODSEQ, non-fatal

## Concepts
- himalaya CLI
- IMAP envelope search

_Importance: 2 · Confidence: 1_
