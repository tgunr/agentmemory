---
type: CommandRun
title: Failed git stash show command for i18n files
description: Attempted to view stash diff for en.ts and types.ts; command errored
resource: agentmemory://observation/obs_mv2qftan_393f045e0e13
tags: ["git stash", "i18n", "internationalization", "pathspec", "git diff", "commandrun"]
timestamp: 2026-10-10T18:33:22.698717+00:00
source: agentmemory
session_id: 20261010_125129_b40f5d
importance: 3
confidence: 1
---
# Summary

The agent tried to inspect git stash@{0} for changes to two internationalization files (English translations and type definitions) in the hermes-agent repository. The command failed with exit code 1 because git treated the file paths as additional revisions instead of pathspecs, indicating the -- separator was not properly recognized or unsupported in this git context.

## Facts
- Command attempted: git stash show -p stash@{0} -- apps/desktop/src/i18n/en.ts apps/desktop/src/i18n/types.ts
- Working directory: /Users/davec/.hermes/hermes-agent
- Error message: Too many revisions specified: 'stash@{0}' 'apps/desktop/src/i18n/en.ts' 'apps/desktop/src/i18n/types.ts'
- Exit code: 1 (non-zero)
- Target files: apps/desktop/src/i18n/en.ts and apps/desktop/src/i18n/types.ts
- git interpreted file paths as revisions rather than pathspecs

## Concepts
- git stash
- i18n
- internationalization
- pathspec
- git diff

## Files
- `apps/desktop/src/i18n/en.ts`
- `apps/desktop/src/i18n/types.ts`

_Importance: 3 · Confidence: 1_
