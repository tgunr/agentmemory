---
type: CommandRun
title: Inspect lefthook.yml pre-push hook
description: Checking git hook configuration via terminal
resource: agentmemory://observation/obs_mxnl6ata_8d65c94e22b0
tags: ["git hooks", "lefthook", "pre-push hook", "just runner", "CI/CD automation", "commandrun"]
timestamp: 2026-12-14T18:08:35.134009+00:00
source: agentmemory
session_id: local-1137f7085b718519b9e6eb0b02279f64604e62fe748871abdd688cefb0d501f4
importance: 4
confidence: 1
---
# Summary

The agent searched for the 'pre-push' configuration in lefthook.yml to understand the pre-push validation workflow. It identified that a 'just' command is used to run linting, typechecking, and guards on changed files.

## Facts
- lefthook.yml contains a 'pre-push' hook
- The pre-push hook runs the command: "{just} pre-push --from-stdin"
- The hook executes a job named "fast changed-files lint, typecheck, and guards"
- The job uses stdin (use_stdin: true)

## Concepts
- git hooks
- lefthook
- pre-push hook
- just runner
- CI/CD automation

## Files
- `lefthook.yml`

_Importance: 4 · Confidence: 1_
