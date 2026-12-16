---
type: CommandRun
title: Analyze Warp OSS logs and window state
description: Searching for ERROR logs and inspecting window properties via AppleScript
resource: agentmemory://observation/obs_mxotqjxd_958f30f098e3
tags: ["SQLite indexing", "TOML parsing error", "Secure Storage", "AppleScript window inspection", "commandrun"]
timestamp: 2026-12-15T14:56:03.169673+00:00
source: agentmemory
session_id: local-e794e8af3b08edf2eb8c037081629dcd5480f12949929dc236e1694514a705c0
importance: 5
confidence: 1
---
# Summary

The user executed a compound command to extract error logs from the warp-oss.log and inspect window metadata. The logs reveal issues with secure storage access, a missing SQLite index, and a TOML parsing error in the Codex configuration.

## Facts
- SecureStorageError(NotFound) occurred in warp_server_auth::auth_state.
- SQLite error 284 indicates a missing index on object_permissions(subject_type).
- Codex TOML normalization failed due to a parse error at line 52, column 1.
- System window '~\' is positioned at [1920, 184] with size [1991, 1167].

## Concepts
- SQLite indexing
- TOML parsing error
- Secure Storage
- AppleScript window inspection

## Files
- `~/Library/Logs/warp-oss.log`

_Importance: 5 · Confidence: 1_
