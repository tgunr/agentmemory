---
type: CommandRun
title: Explored tui_gateway directory and searched TUI for usage data source
description: Ran ls on ~/.hermes/hermes-agent/tui_gateway/ and grepped TUI hooks/state for "usage"
resource: agentmemory://observation/obs_mu9i8bkd_5f7d4a6efbf6
tags: ["tui_gateway", "status/usage data lookup", "commandrun"]
timestamp: 2026-09-20T07:38:17.100061+00:00
source: agentmemory
session_id: 20260912_071642_47f640
importance: 4
confidence: 1
---
# Summary

The agent listed the tui_gateway package contents to understand its structure and searched the TUI frontend hooks and state files for where status/usage data is consumed. The grep found no matches, indicating usage information is either retrieved through a different code path, different keyword, or located outside the searched directories.

## Facts
- Directory ~/.hermes/hermes-agent/tui_gateway/ contains Python modules including agent_callbacks.py, billing_view.py, compute_host.py, session_*.py, user_messages.py, ws.py, and others
- grep for "usage" in ui-tui/src/hooks/use-gateway*.ts* and ui-tui/src/state/*.ts returned no results
- Command exited with code 0 and no error

## Concepts
- tui_gateway
- status/usage data lookup

## Files
- `~/.hermes/hermes-agent/tui_gateway/`
- `ui-tui/src/hooks/use-gateway*.ts*`
- `ui-tui/src/state/*.ts`

_Importance: 4 · Confidence: 1_
