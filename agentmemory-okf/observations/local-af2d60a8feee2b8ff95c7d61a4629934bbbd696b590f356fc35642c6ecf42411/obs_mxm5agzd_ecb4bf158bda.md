---
type: Error
title: git commit blocked by pre-commit oxlint errors
description: lefthook pre-commit hook rejected commit in hermes-agent repo
resource: agentmemory://observation/obs_mxm5agzd_ecb4bf158bda
tags: ["pre-commit hook", "oxlint", "lefthook", "git commit", "React hooks exhaustive-deps", "import sorting", "error"]
timestamp: 2026-12-13T17:56:09.721418+00:00
source: agentmemory
session_id: local-af2d60a8feee2b8ff95c7d61a4629934bbbd696b590f356fc35642c6ecf42411
importance: 5
confidence: 1
---
# Summary

A git commit was attempted in the hermes-agent repository but was blocked by the lefthook pre-commit hook. The oxlint linter reported a syntax error in project-menu.test.tsx, an import sort error in use-statusbar-items.test.tsx, and a React hook dependency warning in use-statusbar-items.tsx, causing the commit to fail with exit code 1 before git log could run.

## Facts
- Attempted command: git commit -m "fix: resolve rebase conflict markers committed during v1.0.3 rebase" followed by git log --oneline -2
- Working directory: /Users/davec/.hermes/hermes-agent with virtual environment activated
- Pre-commit hook runner: lefthook v2.2.1
- oxlint failed with exit code 1 after 2.73 seconds
- Error: src/app/chat/sidebar/projects/project-menu.test.tsx:221:1 - Expected `}` but found `EOF`
- Error: src/app/shell/hooks/use-statusbar-items.test.tsx:9:1 - perfectionist(sort-imports) expected "@/api/client" before "@/app/chat/sidebar/projects/workspace-groups"
- Warning: src/app/shell/hooks/use-statusbar-items.tsx:730:34 - react-hooks(exhaustive-deps) missing dependencies in useMemo
- Commit was not created; git log did not execute due to hook failure
- Duration: 16661ms, exit code: 1

## Concepts
- pre-commit hook
- oxlint
- lefthook
- git commit
- React hooks exhaustive-deps
- import sorting

## Files
- `src/app/chat/sidebar/projects/project-menu.test.tsx`
- `src/app/shell/hooks/use-statusbar-items.test.tsx`
- `src/app/shell/hooks/use-statusbar-items.tsx`

_Importance: 5 · Confidence: 1_
