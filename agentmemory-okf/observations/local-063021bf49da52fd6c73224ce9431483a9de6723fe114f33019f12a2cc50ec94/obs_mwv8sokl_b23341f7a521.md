---
type: CommandRun
title: Git commit failed due to pre-commit hook error
description: Attempting to commit project hierarchy changes
resource: agentmemory://observation/obs_mwv8sokl_b23341f7a521
tags: ["git commit", "lefthook", "pre-commit hook", "ruff linter", "python linting", "commandrun"]
timestamp: 2026-11-24T22:04:31.461118+00:00
source: agentmemory
session_id: local-063021bf49da52fd6c73224ce9431483a9de6723fe114f33019f12a2cc50ec94
importance: 5
confidence: 1
---
# Summary

The attempt to commit changes regarding the project hierarchy failed because the pre-commit hook (lefthook) could not find the 'ruff' executable. This blocked the commit process.

## Facts
- Command: git commit -m "feat(projects): add parent/child hierarchy to project store (parent_id)"
- Lefthook pre-commit hook failed during 'lint python' stage
- Error: 'sh: ruff: command not found' (exit status 127)

## Concepts
- git commit
- lefthook
- pre-commit hook
- ruff linter
- python linting

## Files
- `~/.hermes/hermes-agent`

_Importance: 5 · Confidence: 1_
