---
type: FileRead
title: Read skill_commands.py command registration and publish logic
description: /Users/davec/.hermes/hermes-agent/agent/skill_commands.py lines 501-560
resource: agentmemory://observation/obs_mt324vhb_f439b524c66d
tags: ["slash command collision detection", "command dedup by normalized slug", "atomic publish under lock", "platform-scoped skill views", "skill command registry", "fileread"]
timestamp: 2026-08-21T14:41:23.035012+00:00
source: agentmemory
session_id: 20260821_090052_235c9e
importance: 7
confidence: 1
---
# Summary

Read the middle section of skill_commands.py showing how skill slash commands are registered, deduplicated, and atomically published. The code guards against collisions with core Hermes commands, dedups by normalized slug, and publishes the commands map together with platform/home tags under a lock to avoid serving another platform's disabled-skill view (#14536). get_skill_commands() triggers rescans on platform scope or home changes.

## Facts
- File path: /Users/davec/.hermes/hermes-agent/agent/skill_commands.py
- Read offset 501, limit 60; total lines 904, file size 37678 bytes
- Skills whose auto-generated slash command collides with a core Hermes command (name or alias via resolve_command()) are skipped from auto-registration but remain loadable via /skill <name>
- Command dedup uses resolved slug key (e.g. "/git_helper" and "/git-helper" normalize together); first-wins preserves local-before-external precedence
- Publication of _skill_commands, _skill_commands_platform, and _skill_commands_home is atomic under _publish_lock to prevent cross-platform stale-tag leaks (bug #14536)
- get_skill_commands() rescans when active platform scope changes (gateway serving Telegram and Discord) or Hermes home changes (profile switching, bug #88023)

## Concepts
- slash command collision detection
- command dedup by normalized slug
- atomic publish under lock
- platform-scoped skill views
- skill command registry

## Files
- `/Users/davec/.hermes/hermes-agent/agent/skill_commands.py`

_Importance: 7 · Confidence: 1_
