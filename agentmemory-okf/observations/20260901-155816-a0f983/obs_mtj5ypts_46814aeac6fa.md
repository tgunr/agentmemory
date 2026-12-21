---
type: CommandRun
title: Terminal command rejected due to invalid notify parameter type
description: post_tool_call hook on terminal tool
resource: agentmemory://observation/obs_mtj5ypts_46814aeac6fa
tags: ["terminal tool parameter validation", "background command execution", "commandrun"]
timestamp: 2026-09-01T21:12:53.051056+00:00
source: agentmemory
session_id: 20260901_155816_a0f983
importance: 4
confidence: 1
---
# Summary

The terminal tool invocation was rejected before executing the nightly indexing script because the notify field was supplied as the string "true" rather than a boolean. The schema requires notify to be either a boolean (true/false) or a list of strings for pattern-based notifications.

## Facts
- Command attempted: bash ~/.hermes/scripts/nightly_okf_index.sh; echo "SCRIPT_EXIT=$?"
- notify parameter was passed as string "true" instead of boolean true
- Tool returned error: notify must be true/false or a list of strings
- background execution mode was requested

## Concepts
- terminal tool parameter validation
- background command execution

## Files
- `~/.hermes/scripts/nightly_okf_index.sh`

_Importance: 4 · Confidence: 1_
