---
type: file_write
title: Create troubleshooting guide for iCloud dataless git repos
description: Documenting macOS FileProvider hang patterns
resource: agentmemory://observation/obs_mxomlgfg_58bd3da92bc4
tags: ["macOS FileProvider", "iCloud dataless files", "EDEADLK (Resource deadlock avoided)", "git index corruption", "brctl download", "git status hang", "file_write"]
timestamp: 2026-12-15T11:36:08.044754+00:00
source: agentmemory
session_id: local-75bdd1d4ab62bfb58cf1abff766f64b51d46aae65705d32067d8532192a74a4c
importance: 5
confidence: 1
---
# Summary

The user wrote a comprehensive technical guide explaining why macOS Git GUI applications hang when repositories are stored in iCloud-synced directories. It details the root cause (dataless files), diagnosis steps using lsof and lstat, and a verified fix procedure using brctl.

## Facts
- macOS iCloud (FileProvider) can evict file contents, leaving "dataless" placeholders (st_blocks == 0, st_size > 0).
- Reading/mmap-ing dataless files can return EDEADLK (Resource deadlock avoided, errno 11).
- Git hangs on `git status` because it attempts to re-hash files when the index is stale and files are dataless.
- Fix involves using `brctl download` on specific file paths to materialize them, rather than recursive directory downloads.
- Stale `.git/index.lock` files may exist after interrupted operations.

## Concepts
- macOS FileProvider
- iCloud dataless files
- EDEADLK (Resource deadlock avoided)
- git index corruption
- brctl download
- git status hang

## Files
- `unspecified_path_in_tool_input`

_Importance: 5 · Confidence: 1_
