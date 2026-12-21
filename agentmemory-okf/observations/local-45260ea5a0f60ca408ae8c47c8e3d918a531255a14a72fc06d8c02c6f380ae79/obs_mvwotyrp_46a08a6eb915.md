---
type: CommandRun
title: Inspect tui_gateway server cwd/workspace methods and contracts
description: terminal python inspection
resource: agentmemory://observation/obs_mvwotyrp_46a08a6eb915
tags: ["tui_gateway", "session.cwd.set", "CANONICAL_METHODS", "METHODS", "commandrun"]
timestamp: 2026-10-31T17:41:29.026158+00:00
source: agentmemory
session_id: local-45260ea5a0f60ca408ae8c47c8e3d918a531255a14a72fc06d8c02c6f380ae79
importance: 4
confidence: 1
---
# Summary

A terminal command imported tui_gateway.server to enumerate cwd/workspace-related methods and check contract registration. Three methods matched (projects.for_cwd, session.cwd.set, session.workspace.move), with session.cwd.set present in METHODS but absent from CANONICAL_METHODS, indicating it may be non-canonical or legacy.

## Facts
- server file: /Users/davec/.hermes/hermes-agent/tui_gateway/server.py
- cwd/workspace methods: projects.for_cwd, session.cwd.set, session.workspace.move
- session.cwd.set in contracts.METHODS: True
- session.cwd.set in contracts.CANONICAL_METHODS: False
- exit code: 0

## Concepts
- tui_gateway
- session.cwd.set
- CANONICAL_METHODS
- METHODS

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/server.py`

_Importance: 4 · Confidence: 1_
