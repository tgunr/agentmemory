---
type: Search
title: Located commands.catalog RPC method in methods_tools.py
description: Grep for @method decorators and catalog references in Hermes TUI gateway
resource: agentmemory://observation/obs_mtf7uteb_a9ba5b2132d0
tags: ["RPC method registry", "@method decorator", "command catalog", "TUI gateway", "Hermes agent", "search"]
timestamp: 2026-08-30T02:54:45.583112+00:00
source: agentmemory
session_id: 20260829_214417_383d1e
importance: 3
confidence: 1
---
# Summary

Grepped the Hermes TUI gateway's tools methods file to determine which RPC method name wraps the catalog function near line 280. Found it is registered as @method("commands.catalog"), alongside the list of all other exposed RPC methods in the file. This establishes the entry point name for further investigation of catalog/command listing behavior.

## Facts
- The catalog function at line 280 is wrapped by @method("commands.catalog") at line 278 in hermes-agent/tui_gateway/methods_tools.py
- Other RPC methods in the file: system.battery (37), process.stop (62), process.list (72), process.kill (84), reload.mcp (107), reload.env (257), cli.exec (431), command.resolve (472), command.dispatch (492), slash.exec (1188), insights.get (1342), rollback.list (1367), rollback.restore (1397), rollback.diff (1455), browser.manage (1478), plugins.list (1495), config.show (1517)
- Comments at lines 396-398 note that consumers rendering the catalog would otherwise require a second RPC, and that data is loaded once per catalog build
- Exit code 0, grep successful

## Concepts
- RPC method registry
- @method decorator
- command catalog
- TUI gateway
- Hermes agent

## Files
- `~/.hermes/hermes-agent/tui_gateway/methods_tools.py`

_Importance: 3 · Confidence: 1_
