---
type: file_edit
title: Update openwarp-providers documentation
description: Patching troubleshooting and logging guidance
resource: agentmemory://observation/obs_mxosurp1_cafc6c720f51
tags: ["macOS LaunchServices", "Keychain ACL prompts", "JWT masking", "Database schema migration", "runtime smoke test", "file_edit"]
timestamp: 2026-12-15T14:31:20.245428+00:00
source: agentmemory
session_id: local-bf8e0f948c58ea7efb555fbfea9ac8eb0fdd2aa5c000a3205dbb89cb87d55591
importance: 5
confidence: 1
---
# Summary

The documentation for openwarp-providers was updated to include critical troubleshooting steps for macOS runtime smoke tests. This includes handling GUI session issues, keychain permission hangs, and distinguishing between different log files after a recent database migration.

## Facts
- Added guidance on launching WarpOss.app via `open` to ensure a valid LaunchServices session.
- Documented macOS keychain ACL hang issue related to ad-hoc signatures and `SecKeychainFindGenericPassword`.
- Provided commands for diagnosing hangs using `sample`, `ps`, and `log show` for `securityd`.
- Included instructions for capturing and cropping security dialog screenshots using `screencapture` and `sips`.
- Clarified difference between `warp-oss.log` and `openwarp.log` regarding the 2026-06-13 database schema migration.

## Concepts
- macOS LaunchServices
- Keychain ACL prompts
- JWT masking
- Database schema migration
- runtime smoke test

## Files
- `openwarp-providers`

_Importance: 5 · Confidence: 1_
