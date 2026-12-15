---
type: CommandRun
title: Run ruff linter on staged files
description: Executing python script for linting check
resource: agentmemory://observation/obs_mwwbfku3_49943cc9995d
tags: ["linting", "ruff", "git staged files", "pre-commit hook", "commandrun"]
timestamp: 2026-11-25T16:06:05.115Z
source: agentmemory
session_id: ses_dee01c6c6ffeNHhKai1yCGsfw7
importance: 3
confidence: 1
---
# Summary

The agent ran a custom python script to verify linting compliance using ruff on currently staged files. This is likely part of a pre-commit or CI validation workflow.

## Facts
- Command executed: python scripts/check --staged --only ruff
- Targeting only staged files
- Restricted to ruff linter

## Concepts
- linting
- ruff
- git staged files
- pre-commit hook

## Files
- `scripts/check`

_Importance: 3 · Confidence: 1_
