---
type: CommandRun
title: Grep Hermes SKILL.md for CLI command references
description: Searched for memory consolidate, okf create, Session Transfer, title-new patterns
resource: agentmemory://observation/obs_mu73hx0g_37ce570fbf92
tags: ["Hermes CLI commands", "memory consolidation", "OKF index creation", "commandrun"]
timestamp: 2026-09-18T15:10:18.205925+00:00
source: agentmemory
session_id: 20260918_073416_f1006f
importance: 3
confidence: 1
---
# Summary

A terminal grep searched two Hermes skill documentation files for CLI command patterns. The agentmemory-hermes-integration SKILL.md documented `hermes memory consolidate` for merging sessions and `hermes okf create` for OKF index creation at lines 56, 62, and 89. This confirms the available Hermes CLI subcommands for session memory management.

## Facts
- Command searched ~/.hermes/skills/autonomous-ai-agents/agentmemory-hermes-integration/SKILL.md and ~/.hermes/skills/agentmemory-hermes-integration/SKILL.md
- Only ~/.hermes/skills/agentmemory-hermes-integration/SKILL.md contained matches
- Line 56: `- `hermes memory consolidate` - merge sessions`
- Line 62: `- `hermes okf create <id> <project>`
- Line 89: `**OKF Index**: `hermes okf create <id>`
- exit_code was 0 with no errors

## Concepts
- Hermes CLI commands
- memory consolidation
- OKF index creation

## Files
- `~/.hermes/skills/agentmemory-hermes-integration/SKILL.md`

_Importance: 3 · Confidence: 1_
