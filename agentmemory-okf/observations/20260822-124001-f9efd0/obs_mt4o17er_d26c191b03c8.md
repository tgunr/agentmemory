---
type: Search
title: Session search: skills pruning and rare/ category move
description: Query "\"new format\" storage" surfaced a prior session on reorganizing ~/.hermes skills into a rare/ category
resource: agentmemory://observation/obs_mt4o17er_d26c191b03c8
tags: ["session search", "skill pruning", "rare/ category", "git commit organization", "storage-backend-abstraction", "TypeScript backend pattern", "search"]
timestamp: 2026-08-22T17:42:09.600128+00:00
source: agentmemory
session_id: 20260822_124001_f9efd0
importance: 4
confidence: 1
---
# Summary

A history search for a "new format" storage topic returned an earlier session where skills were reorganized by moving nine low-frequency skills into a rare/ category. This is tangential context and may be relevant to storage backend abstraction, but the result does not describe any new storage format.

## Facts
- Search used query "\"new format\" storage", limit 6, sort newest, mode discover, detail adaptive.
- Top result: session 20260618_111943_473978, dated June 18, 2026 09:09 AM, source tui, model kilo-auto/balanced, title "Pruning skill sets".
- User asked why there were massive changes and deletions in the skills directory; assistant inspected ~/.hermes/skills with git status and ls.
- Assistant committed a message "Move 9 infrequently-used skills to rare/ category" moving agent-context-migration, file-organizer, humanizer, kanban, session-viewer-ux, skill-creator, storage-backend-abstraction, touchdesigner-mcp, and webhook-subscriptions into rare/.
- Commit message states the active skill list went from 28 to 28 (9 rare + 19 frequently used), reducing catalog noise.
- Prior actions included git reset --soft HEAD~1 and git reset HEAD -- config.yaml skills/.usage.json skills/.hub/ to split commits into skills and non-skills changes.
- storage-backend-abstraction is described in that session as a TypeScript backend pattern skill.

## Concepts
- session search
- skill pruning
- rare/ category
- git commit organization
- storage-backend-abstraction
- TypeScript backend pattern

## Files
- `~/.hermes/skills`
- `~/.hermes/config.yaml`
- `~/.hermes/skills/.usage.json`
- `~/.hermes/skills/.hub`

_Importance: 4 · Confidence: 1_
