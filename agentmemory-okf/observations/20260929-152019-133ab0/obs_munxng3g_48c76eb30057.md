---
type: FileRead
title: Git hooks block origin remote in favor of tg
description: Reviewed /tmp/hooks.txt with pre-push and pre-commit hook scripts
resource: agentmemory://observation/obs_munxng3g_48c76eb30057
tags: ["Git hooks", "pre-push hook", "pre-commit hook", "remote origin blocking", "fileread"]
timestamp: 2026-09-30T09:58:43.513738+00:00
source: agentmemory
session_id: 20260929_152019_133ab0
importance: 4
confidence: 1
---
# Summary

The file /tmp/hooks.txt contains two bash git hooks that enforce repository push and commit policies. The pre-push hook prevents pushing to the origin remote, while the pre-commit hook prevents committing on branches tracking origin upstream branches. Both require using the tg remote instead.

## Facts
- File /tmp/hooks.txt is 685 bytes across 24 lines, fully read without truncation
- Pre-push hook exits with error when remote_name equals origin, directing users to git push tg
- Pre-commit hook exits with error when branch upstream matches origin/*, advising set-upstream-to=tg/main
- Both hooks write error messages to stderr and return exit code 1 on policy violation

## Concepts
- Git hooks
- pre-push hook
- pre-commit hook
- remote origin blocking

## Files
- `/tmp/hooks.txt`

_Importance: 4 · Confidence: 1_
