---
type: CommandRun
title: Validated Hermes quick_commands in all config profiles
description: Script check of ~/.hermes/config.yaml and ~10 profile configs for required quick command entries
resource: agentmemory://observation/obs_mt4mvzqq_bdde2871ecd5
tags: ["Hermes agent configuration", "quick_commands", "YAML validation", "profile configs", "commandrun"]
timestamp: 2026-08-22T17:10:06.766240+00:00
source: agentmemory
session_id: 20260822_120739_79f0ac
importance: 2
confidence: 1
---
# Summary

A validation script scanned the Hermes configuration and every profile config, checking that the 12 expected quick_commands exist with valid exec structure. All passed, confirming the quick-command setup is consistent across profiles.

## Facts
- Expected quick_commands checked: route, classify, optimize, session-transfer, session-merge, session-move, project-list, project-stats, project-detect, action, am, llamacpp-swap (12 total).
- Each entry must be a dict with type 'exec' and a 'command' key; missing or malformed entries reported as MISSING/BAD.
- Checked ~/.hermes/config.yaml plus profiles: ai, cc, default, develop, ollama, personal, ranch, shop, systems (10 configs total).
- All files returned OK with exit_code 0 and output "ALL OK"; no YAML errors.

## Concepts
- Hermes agent configuration
- quick_commands
- YAML validation
- profile configs

## Files
- `~/.hermes/config.yaml`

_Importance: 2 · Confidence: 1_
