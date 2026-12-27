---
type: CommandRun
title: Chrome binary path mismatch diagnostic
description: Terminal check of Chrome/Chromium executables and configured executable_path
resource: agentmemory://observation/obs_my1gknqh_3675fbf5538a
tags: ["browser automation", "Chromium", "executable_path", "configuration mismatch", "commandrun"]
timestamp: 2026-12-24T11:08:33.449672+00:00
source: agentmemory
session_id: local-eb8f12f6fa29ba9d6cc517e2964a872e37a9173d94930bbe7bcc0ef13a2d9a18
importance: 2
confidence: 1
---
# Summary

A terminal diagnostic checked for Chrome/Chromium binaries and the configured browser executable path. The config points to a nonexistent macOS Chrome path while /usr/bin/chromium is available, which may break browser automation on this system.

## Facts
- The macOS Chrome path /Applications/Google Chrome.app/Contents/MacOS/Google Chrome does not exist.
- which google-chrome chromium chromium-browser returned /usr/bin/chromium.
- /home/davec/.hermes/config.yaml line 144 sets executable_path to /Applications/Google Chrome.app/Contents/MacOS/Google Chrome.
- The command exited successfully but revealed a likely platform-specific browser path mismatch.

## Concepts
- browser automation
- Chromium
- executable_path
- configuration mismatch

## Files
- `/home/davec/.hermes/config.yaml`
- `/usr/bin/chromium`

_Importance: 2 · Confidence: 1_
