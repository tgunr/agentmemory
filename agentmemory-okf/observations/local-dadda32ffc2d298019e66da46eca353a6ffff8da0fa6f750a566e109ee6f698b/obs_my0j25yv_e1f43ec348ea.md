---
type: CommandRun
title: Himalaya email list command failed due to invalid option placement
description: Attempted to fetch iCloud and Gmail envelopes after 2026-12-21
resource: agentmemory://observation/obs_my0j25yv_e1f43ec348ea
tags: ["CLI argument ordering", "Himalaya email client", "commandrun"]
timestamp: 2026-12-23T19:30:23.287894+00:00
source: agentmemory
session_id: local-dadda32ffc2d298019e66da46eca353a6ffff8da0fa6f750a566e109ee6f698b
importance: 3
confidence: 1
---
# Summary

The cron task attempted to list recent envelopes from iCloud and Gmail using Himalaya, but the CLI option syntax was invalid. Both account queries failed before producing JSON, preventing any email summary from being generated.

## Facts
- Command invoked `/opt/homebrew/bin/himalaya -o json envelope list` for both default and gmail accounts.
- Himalaya rejected `-o` as an unexpected argument, so both JSON output files were empty.
- Python parsing failed because `ic.json` and `gm.json` contained no JSON.
- No emails were listed and no account messages were returned.

## Concepts
- CLI argument ordering
- Himalaya email client

## Files
- `/tmp/ic.json`
- `/tmp/gm.json`

_Importance: 3 · Confidence: 1_
