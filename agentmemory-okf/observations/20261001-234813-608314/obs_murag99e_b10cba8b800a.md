---
type: discovery
title: Kanban assignee/profile and DXF directory git status check
description: Verified hermes kanban assignees, worker profile existence, and git state of DXF worktree vs imgtagplus fork
resource: agentmemory://observation/obs_murag99e_b10cba8b800a
tags: ["git rev-parse --show-toplevel", "hermes kanban assignee tracking", "hermes profiles directory", "worktree / non-git directory", "discovery"]
timestamp: 2026-10-02T18:20:21.599128+00:00
source: agentmemory
session_id: 20261001_234813_608314
importance: 4
confidence: 1
---
# Summary

Environment check to disambiguate where the DXF work lives: the spotlights/DXF directory is not a git repo while the imgtagplus-fork under Desktop/DXF is a valid repo. Also confirmed that 'worker' is both a kanban assignee with blocked/done tasks and an existing hermes profile directory, relevant to task routing.

## Facts
- hermes kanban assignees: ai, cc, default, designer, ollama, systems, worker
- worker profile exists at /Users/davec/.hermes/profiles/worker (directory confirmed via ls grep)
- kanban assignee statuses: worker is blocked=1, done=1; default done=6; designer done=1; systems done=1; ai, cc, ollama idle
- /Users/davec/Work/spotlights/DXF exists as a directory (drwxr-xr-x, dated Sep 30 06:10) but is NOT a git repository — git rev-parse --show-toplevel returns fatal error
- /Users/davec/Desktop/DXF/imgtagplus-fork IS a git repository (rev-parse --show-toplevel returns that path)

## Concepts
- git rev-parse --show-toplevel
- hermes kanban assignee tracking
- hermes profiles directory
- worktree / non-git directory

## Files
- `/Users/davec/Work/spotlights/DXF`
- `/Users/davec/Desktop/DXF/imgtagplus-fork`
- `/Users/davec/.hermes/profiles/worker`

_Importance: 4 · Confidence: 1_
