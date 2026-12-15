---
type: CommandRun
title: Run Ruff linting on staged files
description: Executing python script for pre-commit linting check
resource: agentmemory://observation/obs_mww6ec8e_0afd42a385a7
tags: ["linting", "Ruff", "git staged files", "python scripts", "commandrun"]
timestamp: 2026-11-25T13:45:09.230Z
source: agentmemory
session_id: ses_dee01c6c6ffeNHhKai1yCGsfw7
importance: 3
confidence: 1
---
# Summary

The agent is running a specialized python script to perform linting checks using Ruff on files currently in the git staging area. This is likely part of a pre-commit or quality assurance workflow.

## Facts
- Command executed: python scripts/check --staged --only ruff
- Targeted only ruff linter
- Filtered for staged files only

## Concepts
- linting
- Ruff
- git staged files
- python scripts

## Files
- `scripts/check`

_Importance: 3 · Confidence: 1_
