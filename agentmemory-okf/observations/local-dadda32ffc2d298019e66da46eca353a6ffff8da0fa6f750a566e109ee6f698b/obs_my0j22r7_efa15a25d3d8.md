---
type: CommandRun
title: Himalaya envelope list rejected --output flag
description: Checked default and gmail accounts for envelopes after 2026-12-21
resource: agentmemory://observation/obs_my0j22r7_efa15a25d3d8
tags: ["Himalaya CLI", "email envelope list", "commandrun"]
timestamp: 2026-12-23T19:30:19.123627+00:00
source: agentmemory
session_id: local-dadda32ffc2d298019e66da46eca353a6ffff8da0fa6f750a566e109ee6f698b
importance: 2
confidence: 1
---
# Summary

The attempted himalaya envelope listing used an unsupported --output option for both default and gmail accounts. The CLI rejected the flag and showed the expected usage, so no email data was retrieved.

## Facts
- Command used /opt/homebrew/bin/himalaya envelope list --account default --output json after 2026-12-21
- Command used /opt/homebrew/bin/himalaya envelope list --account gmail --output json after 2026-12-21
- Both invocations failed with "error: unexpected argument '--output' found"
- Usage shown: himalaya envelope list --account <NAME>
- Exit code reported as 0 despite error output

## Concepts
- Himalaya CLI
- email envelope list

_Importance: 2 · Confidence: 1_
