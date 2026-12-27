---
type: CommandRun
title: Dry run: apply context7-only to DEFAULT profile
description: Terminal command execution showing planned skill disablement
resource: agentmemory://observation/obs_mtf3se50_ec16775e232a
tags: ["context7", "Hermes profile configuration", "skill enablement/disablement", "dry-run mode", "config.yaml persistence", "commandrun"]
timestamp: 2026-08-30T01:00:54.032803+00:00
source: agentmemory
session_id: 20260829_191803_7233ac
importance: 5
confidence: 1
---
# Summary

A dry-run was executed to apply context7-only configuration to the Hermes DEFAULT profile. The plan shows 11 existing skills would be disabled (enabled=True to enabled=False), but no changes were written because --dry-run was used. The user must re-run with --apply to persist the config.yaml changes.

## Facts
- Command: HERMES_HOME=/Users/davec/.hermes/profiles/default python3 ~/.hermes/skills/autonomous-ai-agents/classify/scripts/apply_classify.py --enable context7 --dry-run
- 11 skills planned to be disabled: agentmemory, cloudflare, brave-search, apple-mcp, macos-community, browser-tools, iMCP, sequential-thinking, redmine, docmost, Homebrew
- All planned changes transition from enabled=True to enabled=False
- Dry-run only; no config.yaml written yet. Re-run with --apply to persist.
- Exit code: 0

## Concepts
- context7
- Hermes profile configuration
- skill enablement/disablement
- dry-run mode
- config.yaml persistence

## Files
- `~/.hermes/skills/autonomous-ai-agents/classify/scripts/apply_classify.py`
- `config.yaml`

_Importance: 5 · Confidence: 1_
