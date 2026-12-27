---
type: CommandRun
title: Checked OpenWarp process age and provider edit logs
description: Investigated whether running app includes patch and how provider API keys are logged
resource: agentmemory://observation/obs_muct5qoz_32421b83da5f
tags: ["OpenWarp", "process start time", "provider settings", "API key", "Authorization header", "commandrun"]
timestamp: 2026-09-22T15:07:31.039300+00:00
source: agentmemory
session_id: 20260922_042959_d0b913
importance: 5
confidence: 1
---
# Summary

The running OpenWarp process predates the 09:17 local patch, while its log records multiple provider edits. Only the 14:52 Kilo edit included a non-empty API key, and no Authorization header references appear in the log.

## Facts
- Process 24108 started 2026-09-22 09:12:27 local, before the 09:17 local / 14:17Z patch.
- At 10:07:30 CDT / 15:07:30Z, process elapsed time was 55:03.
- Log's last entries were timestamped 2026-09-22T15:02:28Z.
- SaveAgentProviderEdits events include OLLAMA at 14:14, Kilo at 14:17, 14:17:41, and 14:52, and Ollama Cloud at 15:00.
- Only the Kilo edit at 14:52 carried a non-empty API key; the other logged edits had empty api_key values.
- The log contains 5 "api_key" occurrences and 0 "Authorization" mentions.

## Concepts
- OpenWarp
- process start time
- provider settings
- API key
- Authorization header

## Files
- `/Users/davec/Library/Logs/openwarp.log`

_Importance: 5 · Confidence: 1_
