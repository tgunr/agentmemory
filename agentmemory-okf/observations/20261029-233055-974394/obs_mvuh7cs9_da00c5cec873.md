---
type: CommandRun
title: List contract files and locate assert_complete definition
description: Exploration of tui_gateway contracts module
resource: agentmemory://observation/obs_mvuh7cs9_da00c5cec873
tags: ["contract testing", "registry", "commandrun"]
timestamp: 2026-10-30T04:32:24.438085+00:00
source: agentmemory
session_id: 20261029_233055_974394
importance: 2
confidence: 1
---
# Summary

A directory listing and grep confirmed the contract module structure and located the assert_complete function in registry.py. This is routine exploration with no changes made.

## Facts
- Working directory: /Users/davec/.hermes/hermes-agent
- tests/tui_gateway/contracts/ contains __init__.py, test_generated.py, test_profile_rename_history.py
- tui_gateway/contracts/ contains many contract modules including base.py, canonical.py, registry.py, sessions.py, tools_commands.py
- assert_complete is defined in tui_gateway/contracts/registry.py at line 171 with signature (methods, emitted_events, server_requests)

## Concepts
- contract testing
- registry

## Files
- `tui_gateway/contracts/registry.py`

_Importance: 2 · Confidence: 1_
