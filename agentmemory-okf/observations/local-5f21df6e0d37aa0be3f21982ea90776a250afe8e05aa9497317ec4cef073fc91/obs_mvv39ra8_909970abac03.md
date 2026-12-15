---
type: CommandRun
title: Inspect git repository status and stashes
description: Checking current branch and workspace modifications in ~/.hermes
resource: agentmemory://observation/obs_mvv39ra8_909970abac03
tags: ["git status", "git stash", "version control", "commandrun"]
timestamp: 2026-10-30T14:50:08.089127+00:00
source: agentmemory
session_id: local-5f21df6e0d37aa0be3f21982ea90776a250afe8e05aa9497317ec4cef073fc91
importance: 3
confidence: 1
---
# Summary

The command was executed to assess the current state of the hermes repository. It revealed a highly modified working directory with many pending changes and deletions across various skill modules.

## Facts
- Current branch is master
- Numerous files in skills/ directory have pending modifications (M) or deletions (D)
- One git stash exists: stash@{0} from 2026-06-19
- Modified files include config.yaml, hermes-agent, and various SKILL.md files

## Concepts
- git status
- git stash
- version control

## Files
- `~/.hermes/config.yaml`
- `~/.hermes/hermes-agent`
- `~/.hermes/skills/.bundled_manifest`

_Importance: 3 · Confidence: 1_
