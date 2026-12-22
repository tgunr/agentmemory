---
type: CommandRun
title: Git commit with lefthook pre-commit hooks executed
description: Commit attempted in ~/.hermes/hermes-agent with message about moving session to another profile from row menu
resource: agentmemory://observation/obs_mvuld6m4_228d0490c4b2
tags: ["pre-commit hooks", "lefthook", "git commit", "monorepo linting", "ruff", "commandrun"]
timestamp: 2026-10-30T06:28:54.839794+00:00
source: agentmemory
session_id: 20261029_233055_974394
importance: 5
confidence: 1
---
# Summary

A git commit was attempted in the hermes-agent monorepo. The lefthook pre-commit hook ran lint tasks across Python, web, desktop, shared, TUI, and tests. Python lint could not run because ruff is missing, and shared lint emitted one ignore-pattern warning on a generated gateway contract file, but the commit still succeeded with exit code 0.

## Facts
- Command ran in ~/.hermes/hermes-agent repo with commit message "feat(desktop,gateway): move a session to another profile from the row menu"
- lefthook v2.2.1 pre-commit hook executed multiple lint tasks
- Python lint failed: ruff command not found (exit 127)
- Shared lint on apps/shared/src/gateway-contract.generated.ts reported 1 warning (file ignored by pattern), 0 errors
- Desktop app lint passed; web, bootstrap installer, TUI, and tests lint skipped due to no files
- Overall EXIT=0; git log HEAD shows 088f657ecf plugin-catalog: huddo 0.10.1

## Concepts
- pre-commit hooks
- lefthook
- git commit
- monorepo linting
- ruff

## Files
- `~/.hermes/hermes-agent/apps/shared/src/gateway-contract.generated.ts`

_Importance: 5 · Confidence: 1_
