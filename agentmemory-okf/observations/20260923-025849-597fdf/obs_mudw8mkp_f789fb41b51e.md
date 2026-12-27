---
type: CommandRun
title: Browser automation failed to launch browser-harness daemon
description: Attempted to open https://portal-txpotter.tylertech.cloud/Portal/ via browser_exec
resource: agentmemory://observation/obs_mudw8mkp_f789fb41b51e
tags: ["browser automation", "browser-harness daemon", "Tyler Technologies portal", "AWS WAF", "commandrun"]
timestamp: 2026-09-23T09:21:30.693182+00:00
source: agentmemory
session_id: 20260923_025849_597fdf
importance: 3
confidence: 1
---
# Summary

A browser automation command attempted to open the Potter County Tyler Technologies portal but failed because the browser-harness daemon did not start, preventing page load and navigation.

## Facts
- Tool: browser_exec with code to open Potter County Tyler portal
- Target URL: https://portal-txpotter.tylertech.cloud/Portal/
- Exit code: 1, success: false
- Error: browser-harness: daemon default didn't come up -- check /Users/davec/.config/browser-harness/tmp/bu-default.log
- Workspace: /Users/davec/.hermes/cache/browser-use/workspace/20260923_025849_597fdf

## Concepts
- browser automation
- browser-harness daemon
- Tyler Technologies portal
- AWS WAF

## Files
- `/Users/davec/.config/browser-harness/tmp/bu-default.log`
- `/Users/davec/.hermes/cache/browser-use/workspace/20260923_025849_597fdf`

_Importance: 3 · Confidence: 1_
