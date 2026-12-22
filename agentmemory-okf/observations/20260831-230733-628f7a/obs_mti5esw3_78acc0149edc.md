---
type: CommandRun
title: Browser automation failed due to missing CDP endpoint
description: Attempted to navigate built-in browser to Claude export download URL
resource: agentmemory://observation/obs_mti5esw3_78acc0149edc
tags: ["browser automation", "CDP endpoint", "Browser Use mode", "cloud browser provider", "commandrun"]
timestamp: 2026-09-01T04:09:37.727953+00:00
source: agentmemory
session_id: 20260831_230733_628f7a
importance: 4
confidence: 1
---
# Summary

A browser_exec command tried to navigate a cloud browser to a Claude export download URL, but failed because the BrowserUseBrowserProvider did not expose a CDP endpoint, disabling Browser Use mode. The error directs the agent to use built-in browser tools instead.

## Facts
- Tool used: browser_exec
- Code attempted navigation to https://claude.ai/export/abff1189-619a-44e1-85dc-40353df7068f/download/71859e970485a4597f77ce11c9f02518 with wait_seconds=15 and ignore_security_warnings=True
- Error: Cloud browser provider BrowserUseBrowserProvider returned no CDP endpoint, so Browser Use mode cannot drive it
- Suggested fix: Switch to the built-in browser tools for this provider

## Concepts
- browser automation
- CDP endpoint
- Browser Use mode
- cloud browser provider

_Importance: 4 · Confidence: 1_
