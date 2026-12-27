---
type: CommandRun
title: Extract quick_commands from shop and systems Hermes profiles
description: awk parsed ~/.hermes/profiles/{shop,systems}/config.yaml
resource: agentmemory://observation/obs_mt4ikgbc_d686708a776a
tags: ["Hermes profiles", "YAML configuration", "quick_commands", "commandrun"]
timestamp: 2026-08-22T15:09:09.908602+00:00
source: agentmemory
session_id: 20260822_095657_6e74af
importance: 4
confidence: 1
---
# Summary

Ran an awk one-liner to dump the quick_commands section from two Hermes profile YAML files (shop and systems). The shop profile defines 7 quick commands including project management and session tools, while systems defines only route and session-transfer. Both profiles have hooks_auto_accept disabled.

## Facts
- shop quick_commands (lines 604-635): route, session-merge, session-move, project-list, project-stats, project-detect, session-transfer
- systems quick_commands (lines 600-610): route, session-transfer
- Both profiles have hooks_auto_accept: false
- Shop profile additionally defines platform_hints: {} and hooks: {}
- Most commands invoke python3 scripts under ~/.hermes/skills/

## Concepts
- Hermes profiles
- YAML configuration
- quick_commands

## Files
- `~/.hermes/profiles/shop/config.yaml`
- `~/.hermes/profiles/systems/config.yaml`

_Importance: 4 · Confidence: 1_
