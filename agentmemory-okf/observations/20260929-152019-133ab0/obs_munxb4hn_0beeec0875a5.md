---
type: CommandRun
title: Git fix branches inspection in hermes-agent
description: Ran in /Users/davec/.hermes/hermes-agent
resource: agentmemory://observation/obs_munxb4hn_0beeec0875a5
tags: ["git branch inspection", "git rev-list --count", "hermes-agent", "commandrun"]
timestamp: 2026-09-30T09:49:08.601126+00:00
source: agentmemory
session_id: 20260929_152019_133ab0
importance: 4
confidence: 1
---
# Summary

Inspected three pending fix branches in the hermes-agent repository to compare their commit counts against tg/main and identify the newest remote tracking ref. The branches contain fixes related to terminal config bridging, discovered repos scoping, and profile ordering, with 14, 9, and 1 unmerged commits respectively. The .git/hooks directory does not exist as a directory, indicating no custom git hooks are installed.

## Facts
- Branch tg/fix/gateway-profile-terminal-cwd tip cb6526a395 (2026-07-24), 14 commits ahead of tg/main
- Branch tg/fix/discovered-repos-cross-profile-leak tip 2843ba3a5d (2026-07-04), 9 commits ahead of tg/main
- Branch tg/fix/profile-cwd-config-bridge-order tip fd7ac87e32 (2026-06-19), 1 commit ahead of tg/main
- Newest ref on tg remote is tg/local dated 2026-09-05
- .git/hooks/ is not a directory (no custom hooks installed)
- Git version 2.54.0 (Apple Git-156)

## Concepts
- git branch inspection
- git rev-list --count
- hermes-agent

## Files
- `/Users/davec/.hermes/hermes-agent`

_Importance: 4 · Confidence: 1_
