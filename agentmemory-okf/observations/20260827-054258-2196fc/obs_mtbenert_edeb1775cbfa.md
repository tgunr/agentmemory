---
type: FileRead
title: Read .hermes .gitignore file
description: /Users/davec/.hermes/.gitignore
resource: agentmemory://observation/obs_mtbenert_edeb1775cbfa
tags: ["gitignore", "file exclusion patterns", ".hermes", "fileread"]
timestamp: 2026-08-27T10:53:52.644079+00:00
source: agentmemory
session_id: 20260827_054258_2196fc
importance: 2
confidence: 1
---
# Summary

Read the .gitignore for the .hermes directory, which uses a deny-all default ("/*") with selective re-inclusion via "!" patterns for config and key directories, while excluding generated artifacts (pycache, git-auto-commit) and secrets (.env).

## Facts
- File path: /Users/davec/.hermes/.gitignore
- 24 lines, 409 bytes, not truncated, not binary
- Default policy: ignore everything via "/*" then selectively re-track
- Tracked exceptions: config.yaml, memories/, .gitignore, skills/, scripts/
- Ignored under skills/: .hub/index-cache/, .usage.json, .curator_state, .curator_backups/, **/__pycache__/
- Ignored under scripts/: __pycache__/, **/__pycache__/, .git-auto-commit/, **/.git-auto-commit/
- Secret exclusion: .env

## Concepts
- gitignore
- file exclusion patterns
- .hermes

## Files
- `/Users/davec/.hermes/.gitignore`

_Importance: 2 · Confidence: 1_
