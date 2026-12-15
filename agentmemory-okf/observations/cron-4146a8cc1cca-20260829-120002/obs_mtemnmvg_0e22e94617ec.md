---
type: Error
title: Terminal command blocked by security policy
description: Attempted to inspect Himalaya envelope flags and list JSON output via python3
resource: agentmemory://observation/obs_mtemnmvg_0e22e94617ec
tags: ["security policy", "command execution blocking", "JSON parsing via CLI", "himalaya envelope", "error"]
timestamp: 2026-08-29T17:01:18.600142+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260829_120002
importance: 5
confidence: 1
---
# Summary

The agent tried to run a complex shell pipeline involving a Python one-liner to inspect Himalaya envelopes. The system's security middleware blocked the command because it detected script execution via flags, which is restricted to prevent unauthorized automation.

## Facts
- The command attempted to use `python3 -c` to parse JSON output from `himalaya envelope list`
- Execution was blocked due to security policy against script execution via -e/-c flags in certain contexts
- Error message suggests setting `approvals.cron_mode: approve` in `config.yaml` if such commands are required for automated tasks

## Concepts
- security policy
- command execution blocking
- JSON parsing via CLI
- himalaya envelope

_Importance: 5 · Confidence: 1_
