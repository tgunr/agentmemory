---
type: Search
title: Search for directory change patterns
description: Scanning codebase for working directory and path manipulation logic
resource: agentmemory://observation/obs_mtd9wrn7_2259250ffb95
tags: ["i18n", "systemd unit file", "launchd plist", "working directory", "WorkingDirectory", "search"]
timestamp: 2026-08-28T18:16:43.502513+00:00
source: agentmemory
session_id: 20260828_130314_2620de
importance: 3
confidence: 1
---
# Summary

The search identified how working directories are handled across the project, including UI labels for changing directories and backend service configuration generation for systemd and launchd.

## Facts
- Found 233 matches for directory-related strings.
- en.ts contains i18n strings for "Change working directory" (changeCwdTitle).
- hermes-gateway script generates systemd and launchd unit files that define WorkingDirectory.
- Working directory in service generators is derived from PROJECT_DIR.

## Concepts
- i18n
- systemd unit file
- launchd plist
- working directory
- WorkingDirectory

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/i18n/en.ts`
- `/Users/davec/.hermes/hermes-agent/scripts/hermes-gateway`

_Importance: 3 · Confidence: 1_
