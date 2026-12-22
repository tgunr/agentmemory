---
type: CommandRun
title: Git status reveals widespread modifications and new files in ~/.hermes
description: Ran git status --short and git diff --stat in /Users/davec/.hermes
resource: agentmemory://observation/obs_mt4mwc91_dbeda88dac9d
tags: ["git status", "git diff --stat", "repository changes", "commandrun"]
timestamp: 2026-08-22T17:10:22.977791+00:00
source: agentmemory
session_id: 20260822_120739_79f0ac
importance: 4
confidence: 1
---
# Summary

A git status command in ~/.hermes showed 9 modified tracked files and 21 untracked files/directories, indicating significant ongoing work across configs, memories, skills, and scripts. The diff stat recorded 368 insertions and 56 deletions, with config.yaml and skills/.hub/lock.json being the most heavily modified.

## Facts
- 9 modified tracked files: config.yaml, hermes-agent, memories/MEMORY.md, memories/USER.md, skills/.curator_ledger.jsonl, skills/.hub/audit.log, skills/.hub/lock.json, skills/autonomous-ai-agents/model-selection-routing/references/cli-dispatch.md, skills/autonomous-ai-agents/optimize/references/dispatch.md
- 21 untracked files/directories including scripts/homemade_downloader.py, scripts/sync-skills-from-kilo.sh, and multiple new skills/ directories
- Diff stat: 368 insertions, 56 deletions across 9 files; config.yaml changed 40 lines; skills/.hub/lock.json changed 292 lines; skills/autonomous-ai-agents/optimize/references/dispatch.md added 48 lines
- Command exit code was 0; working directory /Users/davec/.hermes

## Concepts
- git status
- git diff --stat
- repository changes

## Files
- `/Users/davec/.hermes/config.yaml`
- `/Users/davec/.hermes/memories/MEMORY.md`
- `/Users/davec/.hermes/skills/.hub/lock.json`
- `/Users/davec/.hermes/scripts/homemade_downloader.py`

_Importance: 4 · Confidence: 1_
