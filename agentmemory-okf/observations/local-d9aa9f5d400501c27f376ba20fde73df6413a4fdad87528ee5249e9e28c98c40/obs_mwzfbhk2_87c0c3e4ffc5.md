---
type: CommandRun
title: Queried macOS TCC authorization logs via terminal
description: Searched tccd process logs for AUTHREQ_RESULT entries from the last minute
resource: agentmemory://observation/obs_mwzfbhk2_87c0c3e4ffc5
tags: ["macOS TCC framework", "tccd process logs", "AUTHREQ_RESULT", "log show predicate", "commandrun"]
timestamp: 2026-11-27T20:18:11.234982+00:00
source: agentmemory
session_id: local-d9aa9f5d400501c27f376ba20fde73df6413a4fdad87528ee5249e9e28c98c40
importance: 5
confidence: 1
---
# Summary

A terminal command was executed to inspect macOS TCC (Transparency, Consent, Control) authorization results by querying system logs from the tccd process. The results show two authorization events both with authValue=2 (typically indicating denial), suggesting recent access requests were not granted. The follow-up check for categorization prompts returned empty, indicating no user-facing permission dialogs were shown in the queried timeframe.

## Facts
- Command used `log show` with predicate filtering on process "tccd" and message containing "AUTHREQ_RESULT"
- Two AUTHREQ_RESULT entries found: msgID=180.2437 with authValue=2, authReason=4; msgID=874.55835 with authValue=2, authReason=2
- Second query for messages containing "categorize" AND "RESULT" returned no results
- Command exit code was 0 with no error
- Task ID: local-d9aa9f5d400501c27f376ba20fde73df6413a4fdad87528ee5249e9e28c98c40

## Concepts
- macOS TCC framework
- tccd process logs
- AUTHREQ_RESULT
- log show predicate

## Files
- `/var/log/system.log`

_Importance: 5 · Confidence: 1_
