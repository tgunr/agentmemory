---
type: Error
title: Memory write failed: missing action for quick commands doc
description: post_tool_call hook, memory tool, target=memory
resource: agentmemory://observation/obs_mtkd8l0i_109c9bacb4c1
tags: ["memory tool", "hermes config quick_commands", "optimize.py --apply-last", "dry-run vs immediate apply", "mcp_servers flags", "error"]
timestamp: 2026-09-02T17:24:16.862312+00:00
source: agentmemory
session_id: 20260902_121428_4f936f
importance: 4
confidence: 1
---
# Summary

A memory store operation failed because no action (add/replace/remove) was specified. The payload documents /apply and /apply-show quick commands that wrap optimize.py --apply-last and --last, installed via hermes config on 2026-09-02; --apply-last applies changes immediately rather than dry-running.

## Facts
- Memory tool error: "Unknown action 'None'. Use: add, replace, remove", success=false
- /apply and /apply-show quick commands installed 2026-09-02 via `hermes config set quick_commands.apply.*`
- `/apply` runs optimize.py --apply-last: applies saved /optimize suggestion, flips mcp_servers flags, prints /model command to issue manually
- `/apply-show` runs optimize.py --last: show-only, safe inspection
- optimize.py --apply-last is NOT a dry-run — it applies immediately; use --last to inspect first

## Concepts
- memory tool
- hermes config quick_commands
- optimize.py --apply-last
- dry-run vs immediate apply
- mcp_servers flags

_Importance: 4 · Confidence: 1_
