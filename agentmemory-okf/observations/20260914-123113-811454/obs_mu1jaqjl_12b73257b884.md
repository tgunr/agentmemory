---
type: Search
title: Search for systemd and SQLite WAL patterns in hermes skills
description: Searched content in /Users/davec/.hermes/skills for systemd unit directives and WAL references
resource: agentmemory://observation/obs_mu1jaqjl_12b73257b884
tags: ["systemd user units", "SQLite WAL checkpointing", "hermes session recovery", "状态数据库 WAL", "search"]
timestamp: 2026-09-14T17:46:00.019788+00:00
source: agentmemory
session_id: 20260914_123113_811454
importance: 5
confidence: 1
---
# Summary

A content search across the hermes skills directory found 29 matches for systemd user unit patterns (ExecStart=, systemctl --user, daemon-reload) and SQLite WAL references. The results reveal operational knowledge about deploying hermes services as user systemd units, managing SQLite WAL checkpointing during database recovery, and the risk that Time Machine restores overwrite state.db without restoring accompanying WAL/SHM files, which can cause inconsistency.

## Facts
- Search pattern matched "state.db-wal|journal_mode|WAL|systemctl --user|daemon-reload|ExecStart="
- Total count: 29 matches across multiple skill files
- llm-wiki.md contains ExecStart=/path/to/ob sync --continuous and systemctl --user daemon-reload/enable --now obsidian-wiki-sync
- apple-music SKILL.md and deployment-subpath-apache.md document systemd --user unit deployment with loginctl enable-linger
- git-auto-commit-watcher references discuss excluding SQLite WAL/SHM files from fswatch/fsevents on macOS
- hermes-session-recovery SKILL.md advises running PRAGMA wal_checkpoint(TRUNCATE) after DB restore to flush uncheckpointed WAL writes
- time-machine-restore-diagnosis.md notes that state.db-wal and state.db-shm are NOT restored alongside state.db by Time Machine
- webhook-subscriptions SKILL.md uses systemctl --user restart/status for hermes-gateway
- hermes-agent SKILL.md mentions systemctl --user reset-failed hermes-gateway for crash loop recovery

## Concepts
- systemd user units
- SQLite WAL checkpointing
- hermes session recovery
- 状态数据库 WAL

## Files
- `/Users/davec/.hermes/skills/research/research-tools/references/llm-wiki.md`
- `/Users/davec/.hermes/skills/media/apple-music/SKILL.md`
- `/Users/davec/.hermes/skills/media/apple-music/references/deployment-subpath-apache.md`
- `/Users/davec/.hermes/skills/software-development/git-auto-commit-watcher/references/fswatch-excludes.md`
- `/Users/davec/.hermes/skills/software-development/git-auto-commit-watcher/SKILL.md`
- `/Users/davec/.hermes/skills/autonomous-ai-agents/hermes-session-recovery/SKILL.md`
- `/Users/davec/.hermes/skills/rare/webhook-subscriptions/SKILL.md`
- `/Users/davec/.hermes/skills/autonomous-ai-agents/hermes-session-recovery/references/time-machine-restore-diagnosis.md`
- `/Users/davec/.hermes/skills/autonomous-ai-agents/hermes-agent/SKILL.md`
- `/Users/davec/.hermes/skills/autonomous-ai-agents/hermes-self-hosted/templates/hermes-gateway.servi`

_Importance: 5 · Confidence: 1_
