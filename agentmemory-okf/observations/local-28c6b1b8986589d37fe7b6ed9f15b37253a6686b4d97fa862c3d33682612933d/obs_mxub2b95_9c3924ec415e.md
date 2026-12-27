---
type: CommandRun
title: Grep for gateway attach and prompt.submit in docs
description: Ran in ~/.hermes/hermes-agent against two developer-guide markdown files
resource: agentmemory://observation/obs_mxub2b95_9c3924ec415e
tags: ["documentation grep", "gateway attach", "prompt.submit", "Hermes docs", "commandrun"]
timestamp: 2026-12-19T10:59:56.153605+00:00
source: agentmemory
session_id: local-28c6b1b8986589d37fe7b6ed9f15b37253a6686b4d97fa862c3d33682612933d
importance: 3
confidence: 1
---
# Summary

A terminal grep command searched two Hermes documentation files for `gateway attach` and `prompt.submit`. The results confirm `prompt.submit` is a gateway-served event used for rewinding/editing session history, and `hermes gateway attach --json` is the public attach mechanism for local clients with custom UIs.

## Facts
- Command completed successfully in 125ms with no error
- gateway-internals.md references `hermes gateway attach --start`, `--recover`, and `--json` at lines 540-643
- `hermes gateway attach --json` is the public attach step for a local client with its own UI (line 643)
- programmatic-integration.md lists `prompt.submit` among gateway-served events (line 101)
- programmatic-integration.md has a "Rewinding history on `prompt.submit`" section at line 119
- `prompt.submit` is described as a destructive rewrite of session durable rows honored only under conditions

## Concepts
- documentation grep
- gateway attach
- prompt.submit
- Hermes docs

## Files
- `apps/docs/content/en/developer-guide/gateway-internals.md`
- `apps/docs/content/en/developer-guide/programmatic-integration.md`

_Importance: 3 · Confidence: 1_
