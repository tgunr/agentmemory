---
type: CommandRun
title: Run Ruff linting on staged files
description: Executing pre-commit style linting
resource: agentmemory://observation/obs_mwwbql0c_f4dce1b1b594
tags: ["linting", "Ruff", "pre-commit hooks", "static analysis", "commandrun"]
timestamp: 2026-11-25T16:14:38.556Z
source: agentmemory
session_id: ses_dee01c6c6ffeNHhKai1yCGsfw7
importance: 3
confidence: 0.9
---
# Summary

The agent is running a linting check using Ruff specifically on staged files via a custom python script. This is likely part of a pre-commit or quality assurance workflow.

## Facts
- Command: python scripts/check --staged --only ruff
- Tool used: bash

## Concepts
- linting
- Ruff
- pre-commit hooks
- static analysis

## Files
- `scripts/check`

_Importance: 3 · Confidence: 0.9_
