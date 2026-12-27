---
type: CommandRun
title: Hermes quick_commands config inspected via grep
description: Searched develop profile config.yaml and .env for optimize/classify/route terms
resource: agentmemory://observation/obs_mt4i5tsw_755373ad0b6f
tags: ["Hermes CLI quick_commands configuration", "model selection routing script", "profile config.yaml", "commandrun"]
timestamp: 2026-08-22T14:57:47.547897+00:00
source: agentmemory
session_id: 20260822_095657_6e74af
importance: 3
confidence: 1
---
# Summary

A terminal grep was run to locate routing-related configuration in the Hermes develop profile. The only match was the route quick_command in config.yaml pointing to the model-selection-routing router.py script. The quick_commands block and surrounding security settings were also displayed.

## Facts
- Command searched ~/.hermes/profiles/develop/config.yaml and ~/.hermes/profiles/develop/.env for "optimize", "classify", or "/route"
- Only match found: config.yaml line 599 command: python3 ~/.hermes/skills/autonomous-ai-agents/model-selection-routing/scripts/router.py
- quick_commands section starts at line 597 with route (slash type), session-merge, session-move, project-list, project-stats, project-detect, session-transfer entries
- Security settings visible: hooks_auto_accept: false, allow_private_urls: false, redact_secrets: true, tirith_enabled: true
- Exit code 0, no errors

## Concepts
- Hermes CLI quick_commands configuration
- model selection routing script
- profile config.yaml

## Files
- `~/.hermes/profiles/develop/config.yaml`
- `~/.hermes/profiles/develop/.env`

_Importance: 3 · Confidence: 1_
