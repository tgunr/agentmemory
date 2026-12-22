---
type: CommandRun
title: Test use coins command with session linking and dedup
description: Isolated e2e test using temp profile, state.db, and projects.yaml
resource: agentmemory://observation/obs_mtd893a4_b6633fca0f5c
tags: ["CLI command testing", "session linking", "deduplication", "proyecto", "commandrun"]
timestamp: 2026-08-28T17:30:19.225299+00:00
source: agentmemory
session_id: 20260828_122050_a979c1
importance: 5
confidence: 1
---
# Summary

Ran an isolated e2e test of the "use coins" command against copies of state.db and projects.yaml in /tmp/projtest. The command linked session TESTSESS123 to project coins, recorded the session in the registry with a note, and correctly skipped the state.db cwd update because no session row existed. A re-run confirmed deduplication by reporting the session was already linked.

## Facts
- Script: ~/.hermes/profiles/cc/skills/productivity/projects/scripts/projects.py
- Command: python3 projects.py use coins --session TESTSESS123 --note "e2e test of use command"
- Environment: HERMES_HOME=/tmp/projtest, HERMES_PROJECT_FILE=/tmp/projtest/projects.yaml
- Project path resolved: /Volumes/projects/uv/coins
- AGENTS.md available at /Volumes/projects/uv/coins/AGENTS.md
- Registry sessions[] under coins contains: session_id TESTSESS123, linked 2026-08-28 17:30 UTC, note "e2e test of use command"
- state.db has no session row for TESTSESS123, so cwd update was skipped
- Re-run produced dedup message: "session TESTSESS123 already linked to 'coins'"
- Exit code: 0

## Concepts
- CLI command testing
- session linking
- deduplication
- proyecto

## Files
- `~/.hermes/profiles/cc/skills/productivity/projects/scripts/projects.py`
- `/tmp/projtest/projects.yaml`
- `/tmp/projtest/state.db`

_Importance: 5 · Confidence: 1_
