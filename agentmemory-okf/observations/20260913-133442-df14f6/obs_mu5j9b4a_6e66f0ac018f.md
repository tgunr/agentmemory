---
type: CommandRun
title: Listed Hermes skills directory contents
description: Ran ls -la on /Users/davec/.hermes/skills/ to inspect available agent skills
resource: agentmemory://observation/obs_mu5j9b4a_6e66f0ac018f
tags: ["hermes skills directory", "agent skills", "symlink", "commandrun"]
timestamp: 2026-09-17T12:55:58.087486+00:00
source: agentmemory
session_id: 20260913_133442_df14f6
importance: 2
confidence: 1
---
# Summary

Executed a directory listing of the Hermes skills folder to inventory installed agent skills. The output reveals a mix of hidden curator/usage metadata files and visible skill directories, including a symlink to an external agents-sdk skills location. This provides context for what capabilities are available in the Hermes agent environment.

## Facts
- Directory /Users/davec/.hermes/skills/ contains 79 items
- Hidden system files present: .archive, .bundled_manifest, .curator_backups, .curator_ledger.jsonl, .curator_state, .hub, .locks, .usage.json, .usage.json.lock
- Visible skill directories include: agent-behavior, agentmemory-hermes-integration, api-key-testing, apple, autonomous-ai-agents, aviation, basic-memory-obsidian-backfill
- agents-sdk is a symlink pointing to ../../.agents/skills/agents-sdk
- Command completed successfully with exit code 0

## Concepts
- hermes skills directory
- agent skills
- symlink

## Files
- `/Users/davec/.hermes/skills/`
- `/Users/davec/.hermes/skills/agents-sdk`

_Importance: 2 · Confidence: 1_
