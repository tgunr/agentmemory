---
type: CommandRun
title: TCC log query for categorize-panel-voice returned no AUTHREQ matches
description: macOS log show predicate on tccd process, 2-minute window
resource: agentmemory://observation/obs_mwzfbrc0_ab6fee81d057
tags: ["macOS TCC (Transparency Consent Control)", "log show predicate syslog", "AUTHREQ categorize-panel-voice", "commandrun"]
timestamp: 2026-11-27T20:18:23.904624+00:00
source: agentmemory
session_id: local-d9aa9f5d400501c27f376ba20fde73df6413a4fdad87528ee5249e9e28c98c40
importance: 2
confidence: 1
---
# Summary

A terminal command searched macOS system logs for TCC AUTHREQ entries containing "categorize-panel-voice" over the last 2 minutes. The query returned no matches (exit code 1), which the tool reports as a non-error condition. This indicates no recent TCC authorization requests were logged for that app process.

## Facts
- Tool: terminal, command: log show --predicate 'process == "tccd" AND message CONTAINS "categorize-panel-voice"' --last 2m --style syslog | grep "AUTHREQ"
- Exit code: 1, duration: 1518ms, status: error, tool output empty
- Exit code meaning: No matches found (not an error)
- Task ID: local-d9aa9f5d400501c27f376ba20fde73df6413a4fdad87528ee5249e9e28c98c40

## Concepts
- macOS TCC (Transparency Consent Control)
- log show predicate syslog
- AUTHREQ categorize-panel-voice

_Importance: 2 · Confidence: 1_
