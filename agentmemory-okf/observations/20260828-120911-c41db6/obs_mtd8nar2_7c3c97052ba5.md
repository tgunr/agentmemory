---
type: CommandRun
title: Hermes desktop build, dist, and launch
description: Ran npm build and dist:mac in /Users/davec/.hermes/hermes-agent/apps/desktop, then launched Hermes.app
resource: agentmemory://observation/obs_mtd8nar2_7c3c97052ba5
tags: ["vite build", "electron mac distribution", "Hermes desktop app", "TEST-SWITCHER-BUTTON", "pgrep process management", "commandrun"]
timestamp: 2026-08-28T17:41:22.091505+00:00
source: agentmemory
session_id: 20260828_120911_c41db6
importance: 5
confidence: 1
---
# Summary

The command built the Hermes desktop app with vite (exit 0) and attempted a macOS distribution build (exit 1). Despite the dist failure, distribution assets were present and TEST-SWITCHER-BUTTON appeared once in the built JS bundle. Any existing Hermes process was killed, then the app at release/mac-arm64/Hermes.app was opened and confirmed running under PID 27428.

## Facts
- Working directory: /Users/davec/.hermes/hermes-agent/apps/desktop
- vite build exit code: 0 (success)
- dist:mac exit code: 1 (failure)
- Assertion passed: dist/index.html + assets present
- TEST-SWITCHER-BUTTON count in dist/assets/index-*.js: 1
- Existing Hermes process killed before relaunch
- Hermes.app launched successfully with PID 27428
- Build logs: /tmp/hb-b3.log and /tmp/hb-d3.log

## Concepts
- vite build
- electron mac distribution
- Hermes desktop app
- TEST-SWITCHER-BUTTON
- pgrep process management

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop`
- `/tmp/hb-b3.log`
- `/tmp/hb-d3.log`
- `dist/assets/index-*.js`
- `release/mac-arm64/Hermes.app`

_Importance: 5 · Confidence: 1_
