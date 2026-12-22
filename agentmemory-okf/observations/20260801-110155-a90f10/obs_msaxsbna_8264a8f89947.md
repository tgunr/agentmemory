---
type: FileRead
title: Hermes CLI config read: route command and allowlist
description: Partial read of /Users/davec/.hermes/profiles/default/config.yaml
resource: agentmemory://observation/obs_msaxsbna_8264a8f89947
tags: ["Hermes CLI config", "model selection routing", "command allowlist", "YAML configuration", "fileread"]
timestamp: 2026-08-01T22:22:06.059221+00:00
source: agentmemory
session_id: 20260801_110155_a90f10
importance: 3
confidence: 1
---
# Summary

The Hermes configuration YAML was partially read, exposing a route quick command that delegates to a Python model-selection router script and a command allowlist entry for shell commands via -c/-lc flags. Only the first 5 of 43 lines were returned due to truncation.

## Facts
- File path: /Users/davec/.hermes/profiles/default/config.yaml
- Command allowlist contains: shell command via -c/-lc flag
- Quick command "route" executes: python3 ~/.hermes/skills/autonomous-ai-agents/model-selection-routing/scripts/router.py "$1"
- File size: 1101 bytes, total lines: 43, truncated after 5 lines
- Hint: continue reading with offset=6

## Concepts
- Hermes CLI config
- model selection routing
- command allowlist
- YAML configuration

## Files
- `/Users/davec/.hermes/profiles/default/config.yaml`

_Importance: 3 · Confidence: 1_
