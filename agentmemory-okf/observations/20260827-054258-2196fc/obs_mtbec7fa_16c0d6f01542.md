---
type: FileRead
title: Read Hermes config.yaml lines 501-648
description: offset 501 of /Users/davec/.hermes/config.yaml
resource: agentmemory://observation/obs_mtbec7fa_16c0d6f01542
tags: ["Hermes config", "YAML configuration", "child agent orchestration", "quick commands", "skill management", "fileread"]
timestamp: 2026-08-27T10:45:09.829493+00:00
source: agentmemory
session_id: 20260827_054258_2196fc
importance: 3
confidence: 1
---
# Summary

The user read lines 501-648 of /Users/davec/.hermes/config.yaml, exposing Hermes system configuration for child agent orchestration, skills, curator, chat platform integrations, approvals, and quick commands. Key operational settings include 10 max concurrent children, smart approval mode with 300-second timeout, and exec-type quick commands for routing, classification, and session management.

## Facts
- child_timeout_seconds: 600, max_concurrent_children: 10, max_spawn_depth: 1
- orchestrator_enabled: true, subagent_auto_approve: false
- goals.max_turns: 20
- skills.external_dirs: ~/sources/hermes-knowledge/skills, template_vars: true, inline_shell: false
- skills.disabled includes: airtable, claude-code, codex, obsidian, touchdesigner-mcp, youtube-content, and others
- curator.enabled: true, interval_hours: 168, min_idle_hours: 2, stale_after_days: 30, prune_builtins: true
- timezone: ''
- slack.require_mention: true; discord.require_mention: true, auto_thread: true, history_backfill: true, max_attachment_bytes: 33554432
- telegram.reactions: false; mattermost.require_mention: true; matrix.require_mention: true
- approvals.mode: smart, timeout: 300, cron_mode: deny, mcp_reload_confirm: true
- command_allowlist lists: hermes update, script execution via -e/-c, overwrite project env/config, heredoc, shell via -c/-lc
- quick_commands defined: route, classify, optimize (autonomous-ai-agents scripts), session-transfer, session-merge (type: exec)

## Concepts
- Hermes config
- YAML configuration
- child agent orchestration
- quick commands
- skill management

## Files
- `/Users/davec/.hermes/config.yaml`

_Importance: 3 · Confidence: 1_
