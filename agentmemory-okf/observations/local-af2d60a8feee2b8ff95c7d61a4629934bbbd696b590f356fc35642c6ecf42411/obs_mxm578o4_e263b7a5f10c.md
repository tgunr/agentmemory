---
type: CommandRun
title: Git commit blocked by lefthook desktop lint environment
description: Attempted commit in /Users/davec/.hermes/hermes-agent failed because pre-commit hook requires sourced Hermes environment.
resource: agentmemory://observation/obs_mxm578o4_e263b7a5f10c
tags: ["lefthook", "pre-commit hooks", "Git commit", "Hermes dev environment", "rebase conflict resolution", "commandrun"]
timestamp: 2026-12-13T17:53:38.980549+00:00
source: agentmemory
session_id: local-af2d60a8feee2b8ff95c7d61a4629934bbbd696b590f356fc35642c6ecf42411
importance: 4
confidence: 1
---
# Summary

The agent attempted to commit staged changes to resolve rebase conflict markers from the v1.0.3 rebase. The pre-commit hook stopped the commit because the desktop app lint requires the Hermes dev environment to be sourced first. Re-running after activating the environment at the repository root is needed.

## Facts
- Command ran cd /Users/davec/.hermes/hermes-agent && git add -A && git commit -q -m "fix: resolve rebase conflict markers committed during v1.0.3 rebase" && git log --oneline -2.
- Lefthook v2.2.1 pre-commit hook ran and lint desktop app failed with exit status 1.
- Lefthook reported git hook needs the Hermes dev environment: run source ./activate at the checkout root, then retry.
- Other lefthook linters skipped because no staged files matched or no files for inspection.
- The commit did not complete due to the non-zero exit; git log output was not returned.

## Concepts
- lefthook
- pre-commit hooks
- Git commit
- Hermes dev environment
- rebase conflict resolution

## Files
- `/Users/davec/.hermes/hermes-agent/activate`

_Importance: 4 · Confidence: 1_
