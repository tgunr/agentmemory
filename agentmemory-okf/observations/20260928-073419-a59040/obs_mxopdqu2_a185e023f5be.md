---
type: file_edit
title: Update system memory and operational notes
description: Staging batch memory updates for technical configurations
resource: agentmemory://observation/obs_mxopdqu2_a185e023f5be
tags: ["IMAP envelope search", "SAMBA mount constraints", "API authentication", "cron working directory", "himalaya", "file_edit"]
timestamp: 2026-12-15T12:54:07.130919+00:00
source: agentmemory
session_id: 20260928_073419_a59040
importance: 5
confidence: 1
---
# Summary

The agent staged several memory updates to refine technical knowledge regarding Himalaya IMAP queries, Abacus.ai API usage, SAMBA filesystem limitations, and Hermes cron job configurations.

## Facts
- himalaya: `envelope search` uses `after <date>` (day-exclusive); `envelope list` has no date filter.
- himalaya: IMAP may return 0 rows or hang; requires retries.
- himalaya accounts: default is iCloud (davec@mac.com), gmail is davec@carltontc.com; polymicro.net app password is dead.
- Abacus.ai API: Requires ABACUS_API_KEY (s2_) in .env; uses header 'apiKey: KEY' at api.abacus.ai/api/v1/.
- SAMBA mount (/Volumes/projects): Keep venvs and build directories off the mount; execute scripts via `bash x.sh` because shebang execution fails.
- Cron/Hermes: Fix invalid_params cwd error by using `hermes cron edit <id> --workdir /Users/davec`.

## Concepts
- IMAP envelope search
- SAMBA mount constraints
- API authentication
- cron working directory
- himalaya

## Files
- `memory`

_Importance: 5 · Confidence: 1_
