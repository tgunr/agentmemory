---
type: CommandRun
title: Inspect profiles/default config and directory listing
description: Read first 40 lines of config.yaml and list profile contents
resource: agentmemory://observation/obs_mxyl09t9_b96cd991da3c
tags: ["hermes profile configuration", "quick_commands", "command allowlist", "commandrun"]
timestamp: 2026-12-22T10:49:21.837462+00:00
source: agentmemory
session_id: local-be2cb76ffba8afe9eb0c0d456f13bfe3935d0790e6d70bb10bfc16aead0bcebe
importance: 3
confidence: 1
---
# Summary

Ran a read-only inspection of the default profile's config.yaml and directory. The profile defines quick_commands for routing/classification/optimization and session/project management, with one optimize command pointing at a macOS venv path that differs from the Linux python3 used elsewhere.

## Facts
- config.yaml at /home/davec/.hermes/profiles/default/config.yaml (9567 bytes)
- command_allowlist contains: shell command via -c/-lc flag
- quick_commands defined: route, classify, optimize, session-transfer, session-merge, session-move, project-list, project-stats, project-detect, action
- route/classify invoke python3 scripts under ~/sources/hermes-knowledge/skills/...
- optimize uses /Users/davec/.hermes/hermes-agent/.venv/bin/python3 (macOS path) unlike others using /usr/bin/python3
- profile dir contains config.yaml, multiple config.yaml.bak* backups, audio_cache, cron, hooks, image_cache, memories, pairing, plugins, projects.db, projects.yaml, sessions, skills, SOUL.md, state.db, workspace
- command exited 0 with no error

## Concepts
- hermes profile configuration
- quick_commands
- command allowlist

## Files
- `/home/davec/.hermes/profiles/default/config.yaml`

_Importance: 3 · Confidence: 1_
