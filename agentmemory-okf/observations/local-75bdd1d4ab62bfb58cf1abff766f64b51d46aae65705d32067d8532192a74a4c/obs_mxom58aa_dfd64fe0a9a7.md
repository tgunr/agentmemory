---
type: CommandRun
title: Run dataless openwarp diagnostic script
description: Analyzing file system attributes for dataless and mismatching files
resource: agentmemory://observation/obs_mxom58aa_dfd64fe0a9a7
tags: ["dataless files", "stat-mismatch", "extended attributes", "git re-hash", "commandrun"]
timestamp: 2026-12-15T11:23:30.994430+00:00
source: agentmemory
session_id: local-75bdd1d4ab62bfb58cf1abff766f64b51d46aae65705d32067d8532192a74a4c
importance: 6
confidence: 1
---
# Summary

The diagnostic script identified a significant number of files that are marked as dataless (zero blocks but non-zero size) and have stat mismatches compared to the index. This suggests that git may need to re-hash these files or that the file system attributes are inconsistent with the expected index state.

## Facts
- 6312 tracked entries parsed; 6311 have stat-mismatch vs index.
- 4122 files are identified as dataless regular files (blocks=0, size>0).
- Dataless files are marked with 'compressed,dataless' extended attributes.
- A large number of files in app/src/server/server_api/ are both dataless and mismatched.

## Concepts
- dataless files
- stat-mismatch
- extended attributes
- git re-hash

## Files
- `app/src/server/server_api/harness_usage_tests.rs`
- `app/src/server/server_api/integrations.rs`
- `app/src/server/server_api/managed_mcp.rs`
- `app/src/server/server_api/managed_secrets.rs`
- `app/src/server/server_api/managed_secrets_tests.rs`
- `app/src/server/server_api/object.rs`

_Importance: 6 · Confidence: 1_
