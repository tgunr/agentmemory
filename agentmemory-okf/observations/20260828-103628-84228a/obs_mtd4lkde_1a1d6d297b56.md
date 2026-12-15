---
type: CommandRun
title: Verify desktop build version and source synchronization
description: Comparing running app version with git source state
resource: agentmemory://observation/obs_mtd4lkde_1a1d6d297b56
tags: ["version mismatch", "git synchronization", "macOS build verification", "CFBundleShortVersionString", "commandrun"]
timestamp: 2026-08-28T15:48:02.783091+00:00
source: agentmemory
session_id: 20260828_103628_84228a
importance: 5
confidence: 1
---
# Summary

The command checks for version discrepancies between the running macOS application and the local git repository. It confirms that the desktop build (0.17.0) is in sync with the current checked-out source code and identifies the last build timestamp.

## Facts
- Running version on mini.local is 0.17.0
- Pro.local version was previously identified as 0.0.1
- Current git commit is 73bd9b74d5 (Merge remote-tracking branch 'origin/main' into tg-main)
- There are no uncommitted changes in apps/desktop compared to the build
- The release build was last rebuilt on 2026-08-28 10:28:07

## Concepts
- version mismatch
- git synchronization
- macOS build verification
- CFBundleShortVersionString

## Files
- `$HOME/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app/Contents/MacOS/Hermes`

_Importance: 5 · Confidence: 1_
