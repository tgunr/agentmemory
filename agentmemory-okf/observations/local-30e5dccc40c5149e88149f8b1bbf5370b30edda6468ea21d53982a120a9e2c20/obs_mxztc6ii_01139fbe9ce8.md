---
type: CommandRun
title: List email envelopes with himalaya CLI
description: Terminal command listing default account email envelopes
resource: agentmemory://observation/obs_mxztc6ii_01139fbe9ce8
tags: ["himalaya email CLI", "envelope listing", "cron syncoid notifications", "commandrun"]
timestamp: 2026-12-23T07:30:20.538343+00:00
source: agentmemory
session_id: local-30e5dccc40c5149e88149f8b1bbf5370b30edda6468ea21d53982a120a9e2c20
importance: 3
confidence: 1
---
# Summary

A terminal command used the himalaya email CLI to list envelopes from the default account, returning a formatted table of recent messages dated Dec 22-23, 2026. The output included system cron syncoid alerts, security notices, and marketing emails before being truncated. The command completed successfully in 1482ms.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --account default --page-size 40 2>& | sed -n '1,60p'
- Tool: terminal, duration 1482ms, status ok, no error
- Task ID: cron:4146a8cc1cca:f5a826edd50847949c6bad24e3e2501f
- Output table columns: ID, FLAGS, SUBJECT, FROM, DATE, SIZE
- Recent emails dated 2026-12-22 to 2026-12-23, including cron syncoid notifications, Smithery security notice, Klarna, Harbor Freight, Fidelity, Polymaker
- Output truncated after email ID 370007

## Concepts
- himalaya email CLI
- envelope listing
- cron syncoid notifications

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
