---
type: FileRead
title: Read pre-commit hook blocking origin-tracking branches
description: Bash hook in hermes-agent repo enforces upstream remote constraints
resource: agentmemory://observation/obs_muf823od_d2a579b2116d
tags: ["git pre-commit hook", "branch upstream tracking", "git remote origin", "bash script", "fileread"]
timestamp: 2026-09-24T07:40:07.835453+00:00
source: agentmemory
session_id: 10aafa537e2b
importance: 5
confidence: 1
---
# Summary

The hook enforces that commits are not made on branches tracking the origin remote, warning that pushes would target origin and directing users to use a tg/* branch. This protects the repository's intended remote workflow.

## Facts
- File is a bash pre-commit hook at /Users/davec/.hermes/.git/modules/hermes-agent/hooks/pre-commit, 14 lines, 459 bytes.
- Detects current branch via git symbolic-ref --short HEAD and exits 0 if no branch is found (detached HEAD).
- Resolves the branch's upstream with git rev-parse --abbrev-ref and errors out if it starts with "origin/".
- On error it prints instructions to switch to a branch tracking "tg/*" or run git branch --set-upstream-to=tg/main, then exits 1, blocking commits.

## Concepts
- git pre-commit hook
- branch upstream tracking
- git remote origin
- bash script

## Files
- `/Users/davec/.hermes/.git/modules/hermes-agent/hooks/pre-commit`

_Importance: 5 · Confidence: 1_
