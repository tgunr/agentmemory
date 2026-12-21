---
type: Search
title: grep "bang" in desktop and web src: only commit-changelog matches
description: Searching for conventional-commit "!" breaking-change marker handling
resource: agentmemory://observation/obs_mumzxbbj_d435f5d458e3
tags: ["conventional commits", "breaking change detection", "regex named capture groups", "commit changelog generation", "code search", "search"]
timestamp: 2026-09-29T18:14:36.940636+00:00
source: agentmemory
session_id: 20260929_130601_fe5560
importance: 3
confidence: 1
---
# Summary

A recursive grep for the identifier "bang" located the only relevant usage in the desktop app's commit-changelog module, where the named regex group "bang" captures the trailing "!" in a conventional commit header and is used to flag a breaking change. The web app source contains no such handling, indicating breaking-change detection logic currently lives solely in the desktop changelog path.

## Facts
- Search command: grep -rn 'bang' over /Users/davec/.hermes/hermes-agent/apps/desktop/src with --include=*.ts,*.tsx
- Only matches are in apps/desktop/src/lib/commit-changelog.ts
- Line 86: const CONVENTIONAL_HEADER = /^(?<type>[a-zA-Z][a-zA-Z0-9_-]*)(?:\\((?<scope>[^)]+)\\))?(?<bang>!)?:\\s+(?<subject>.+)$/
- Line 103: breaking: Boolean(match.groups.bang)
- Second grep over /Users/davec/.hermes/hermes-agent/web/src returned no output (no matches)
- Exit code 0; execution took 0.39s in a reused session kernel (execution_count 24)

## Concepts
- conventional commits
- breaking change detection
- regex named capture groups
- commit changelog generation
- code search

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/lib/commit-changelog.ts`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src`
- `/Users/davec/.hermes/hermes-agent/web/src`

_Importance: 3 · Confidence: 1_
