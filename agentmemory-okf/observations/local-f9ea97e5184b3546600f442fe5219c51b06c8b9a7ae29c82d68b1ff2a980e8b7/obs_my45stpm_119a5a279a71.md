---
type: CommandRun
title: himalaya envelope list for iCloud and Gmail accounts
description: Cron task cron:4146a8cc1cca:169a447a6f92495e8c7a1b55b00d8bc0
resource: agentmemory://observation/obs_my45stpm_119a5a279a71
tags: ["himalaya email CLI", "envelope list", "JSON email export", "cron task", "commandrun"]
timestamp: 2026-12-26T08:30:17.194105+00:00
source: agentmemory
session_id: local-f9ea97e5184b3546600f442fe5219c51b06c8b9a7ae29c82d68b1ff2a980e8b7
importance: 3
confidence: 1
---
# Summary

Fetched 40 email envelopes each from the iCloud (default) and Gmail accounts using the himalaya CLI, saving JSON results to /tmp/triage/. Both commands succeeded with exit code 0 and no errors, yielding approximately 28 KB of combined email metadata for triage processing.

## Facts
- Ran /opt/homebrew/bin/himalaya envelope list --account default -s 40 --json > /tmp/triage/icloud.json (exit=0)
- Ran /opt/homebrew/bin/himalaya envelope list --account gmail -s 40 --json > /tmp/triage/gmail.json (exit=0)
- gmail.json: 12773 bytes; icloud.json: 15578 bytes; total 28351 bytes
- No stderr output on either account; command duration 2168 ms
- Task ID: cron:4146a8cc1cca:169a447a6f92495e8c7a1b55b00d8bc0

## Concepts
- himalaya email CLI
- envelope list
- JSON email export
- cron task

## Files
- `/tmp/triage/icloud.json`
- `/tmp/triage/gmail.json`
- `/tmp/triage/icloud.err`
- `/tmp/triage/gmail.err`

_Importance: 3 · Confidence: 1_
