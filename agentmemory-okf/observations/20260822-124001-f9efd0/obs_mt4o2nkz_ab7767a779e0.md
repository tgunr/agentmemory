---
type: CommandRun
title: Inspect hermes CLI help output
description: Ran hermes --help and listed autonomous-ai-agents skill directory
resource: agentmemory://observation/obs_mt4o2nkz_ab7767a779e0
tags: ["hermes CLI", "migrate subcommand", "skill directory", "commandrun"]
timestamp: 2026-08-22T17:43:17.215330+00:00
source: agentmemory
session_id: 20260822_124001_f9efd0
importance: 3
confidence: 1
---
# Summary

The agent executed `hermes --help` to discover available CLI subcommands, confirming that `migrate` exists for migrating configuration for retired models or deprecated settings. It also attempted to list the autonomous-ai-agents skill directory under ~/.hermes/skills/, though the output was truncated before that section appeared.

## Facts
- hermes is an AI assistant CLI with tool-calling capabilities
- Available subcommands include migrate, import, skills, chat, model, moa, fallback, worktree, secrets, and many others
- The migrate subcommand migrates configuration for retired models or deprecated settings
- Command also listed ~/.hermes/skills/autonomous-ai-agents/ but output was truncated

## Concepts
- hermes CLI
- migrate subcommand
- skill directory

## Files
- `~/.hermes/skills/autonomous-ai-agents/`

_Importance: 3 · Confidence: 1_
