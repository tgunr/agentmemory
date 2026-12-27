---
type: CommandRun
title: Reproduced MCP server config rewrite logic on test fixture
description: Python script exercising enabled-flag insertion/rewrite path
resource: agentmemory://observation/obs_mtf49kfp_0361835dbf26
tags: ["config rewrite", "MCP server enabled flag", "YAML-like line-based parsing", "commandrun"]
timestamp: 2026-08-30T01:14:15.346428+00:00
source: agentmemory
session_id: 20260829_191803_7233ac
importance: 5
confidence: 1
---
# Summary

A reproduction script exercised the config rewrite logic that manages per-server enabled flags. It inserted enabled: false for two servers lacking the key and rewrote an existing enabled: true to false, confirming the rewrite path mutates three lines. Notably, agentmemory lost its enabled: true because it is absent from enabled_set, a potential footgun worth checking against intended semantics.

## Facts
- Script parsed a YAML-like mcp_servers block with servers: context7, canva, desktop-commander, agentmemory
- enabled_set was {"context7"}; missing_enabled was {"canva", "desktop-commander"}
- Result CHANGED: 3 — inserted enabled: false for canva and desktop-commander, rewrote agentmemory's existing enabled: true to false
- context7 had no enabled line and was not in missing_enabled, so it was left untouched
- Existing enabled lines are rewritten based on enabled_set membership; missing servers get an inserted enabled line only if in missing_enabled

## Concepts
- config rewrite
- MCP server enabled flag
- YAML-like line-based parsing

_Importance: 5 · Confidence: 1_
