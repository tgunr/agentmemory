---
type: CommandRun
title: Checked calendar CLI tools and environment
description: No gws, gcalcli, or khal binaries found in PATH
resource: agentmemory://observation/obs_my0qld52_4a62dbbf0611
tags: ["CLI availability", "environment timezone", "cron diagnostics", "commandrun"]
timestamp: 2026-12-23T23:01:16.358424+00:00
source: agentmemory
session_id: local-9992e7f36d2d56d37c8b4614cd9ab05ad6a4b1d16538918b6501cc6592746d9a
importance: 3
confidence: 1
---
# Summary

A diagnostic command checked for available calendar utilities, inspected config and Hermes directories, and confirmed the current environment. None of the requested calendar CLIs are installed in PATH, while the system timezone is unset and the local date is December 23, 2026 CST.

## Facts
- `which gws gcalcli khal` returned no paths, so none of those calendar tools are available in PATH.
- `~/.config` contains 117 entries, including browser-harness, chromium, Code, fish, and other application configs.
- `~/.hermes` contains agentmemory_observer_debug.log, amazon-access, assets, attachments, audio_cache, auth.json, auth.lock, backend_migration, backups, and bin.
- The TZ environment variable is empty.
- System date at run time was Wed Dec 23 05:01:16 PM CST 2026.
- `~/.local/bin` begins with aax2mp3, autoflake, basic-memory, black, blackd, bm, and other utilities.

## Concepts
- CLI availability
- environment timezone
- cron diagnostics

_Importance: 3 · Confidence: 1_
