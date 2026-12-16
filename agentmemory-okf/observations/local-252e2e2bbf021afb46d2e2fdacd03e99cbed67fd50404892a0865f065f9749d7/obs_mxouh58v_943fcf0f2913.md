---
type: file_edit
title: Patch auth-lib.php to include opcache invalidation
description: Ensuring immediate effect of password resets
resource: agentmemory://observation/obs_mxouh58v_943fcf0f2913
tags: ["OPcache invalidation", "PHP caching", "Race conditions", "opcache_invalidate", "file_edit"]
timestamp: 2026-12-15T15:16:43.855199+00:00
source: agentmemory
session_id: local-252e2e2bbf021afb46d2e2fdacd03e99cbed67fd50404892a0865f065f9749d7
importance: 7
confidence: 1
---
# Summary

Modified the file writing logic in auth-lib.php to explicitly invalidate the OPcache for the modified file. This prevents the application from using an old version of the script cached in memory, which is critical when sensitive data like password hashes are updated.

## Facts
- Added opcache_invalidate call after file rename
- Target file: /Users/davec/.hermes/kanban/workspaces/t_ceef76c5/auth-lib.php
- The patch addresses potential staleness caused by opcache revalidate_freq

## Concepts
- OPcache invalidation
- PHP caching
- Race conditions
- opcache_invalidate

## Files
- `/Users/davec/.hermes/kanban/workspaces/t_ceef76c5/auth-lib.php`

_Importance: 7 · Confidence: 1_
