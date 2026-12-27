---
type: CommandRun
title: Himalaya envelope list returned empty output for both accounts
description: Routine email fetch for default/iCloud and gmail after 2026-12-21
resource: agentmemory://observation/obs_my0j20vk_2b81c365b96e
tags: ["Himalaya CLI", "email envelope listing", "commandrun"]
timestamp: 2026-12-23T19:30:16.688748+00:00
source: agentmemory
session_id: local-dadda32ffc2d298019e66da46eca353a6ffff8da0fa6f750a566e109ee6f698b
importance: 2
confidence: 1
---
# Summary

The scheduled cron task attempted to fetch recent email envelopes from both configured Himalaya accounts. Both commands produced empty files, so no messages could be parsed or reported. This may indicate no matching emails, an unsupported date filter syntax, or a silent Himalaya failure.

## Facts
- Command ran himalaya envelope list --account default --output json after 2026-12-21 and --account gmail similarly
- Both output files (ic.json, gm.json) were empty, causing JSON parse failures
- No email envelopes were retrieved or displayed
- Tool exit code was 0; no explicit error message returned

## Concepts
- Himalaya CLI
- email envelope listing

## Files
- `/tmp/ic.json`
- `/tmp/gm.json`

_Importance: 2 · Confidence: 1_
