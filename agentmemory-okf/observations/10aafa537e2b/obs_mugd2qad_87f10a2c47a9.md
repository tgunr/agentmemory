---
type: CommandRun
title: Git log search for test_bang-related commits in hermes-agent
description: Explored repository history at ~/.hermes/hermes-agent for bang shell feature changes
resource: agentmemory://observation/obs_mugd2qad_87f10a2c47a9
tags: ["git log history search", "CLI bang shell mode", "shell command sanitizer", "commandrun"]
timestamp: 2026-09-25T02:48:21.395141+00:00
source: agentmemory
session_id: 10aafa537e2b
importance: 3
confidence: 1
---
# Summary

The agent ran a git log command to search the hermes-agent repository history for commits matching '*test_bang*'. The output revealed commits related to the CLI bang shell / '!' shell mode feature, including a security fix for shell sanitizer failure-closed behavior and a feature commit enabling command execution without spending a model turn. This helps understand the evolution and testing of the bang shell functionality.

## Facts
- Command: git log --all --oneline --source --remotes -- '*test_bang*' | head -10
- Found commit 7df20a670d tagged v2026.9.21: fix(cli): fail closed without bang shell sanitizer
- Found commit 9704ed86c1: feat(cli): ! shell mode — run a command without spending a model turn
- Found commit d09dacf66a: test: purge low-value tests, lane py10 (412 removed)
- Multiple merge commits from branches ethie/pm-clean, ethie/pm, and ci/pm-clean-final-
- Exit code 0, no errors

## Concepts
- git log history search
- CLI bang shell mode
- shell command sanitizer

## Files
- `~/.hermes/hermes-agent`

_Importance: 3 · Confidence: 1_
