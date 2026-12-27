---
type: Observation
title: Browser automation opened YouTube to test saved vault login
description: post_tool_call hook result for browser_exec
resource: agentmemory://observation/obs_mxyp1q1b_5e1e9eefa85c
tags: ["browser automation", "browser_exec", "Chrome DevTools Protocol (CDP)", "WebSocket", "screenshot capture", "observation"]
timestamp: 2026-12-22T12:42:27.983607+00:00
source: agentmemory
session_id: local-f9d213565e4d34fdedf9f29dcd35d420c407f1283e2746f4025323ec8a15a03a
importance: 4
confidence: 1
---
# Summary

The browser_exec tool ran a script to open YouTube and verify access to a saved vault login. The page loaded successfully, displaying the title "🐴 YouTube" and exposing a Sign in link to Google Accounts. Since no local GUI was available, a screenshot and remote browser CDP/WebSocket URL were returned instead.

## Facts
- Tool name: browser_exec; status: ok; duration: 5889ms; timeout: 180s
- Task ID: local-f9d213565e4d34fdedf9f29dcd35d420c407f1283e2746f4025323ec8a15a03a; Tool call ID: call_5cc407c6541d4800a08144cc
- Opened https://www.youtube.com in a new browser tab via new_tab()
- Page title confirmed as "🐴 YouTube"
- DOM query found a "Sign in" anchor linking to accounts.google.com ServiceLogin
- Screenshot captured at /home/davec/.config/browser-harness/tmp/p-b50483930461/shot.png
- Workspace directory: /home/davec/.hermes/cache/browser-use/workspace/local-f9d213565e4d34fdedf9f29dcd35d420c407f1283e2746f4025323ec8a15a03a
- No local GUI available; liveUrl/CDP WebSocket URL provided for remote viewing (token omitted)

## Concepts
- browser automation
- browser_exec
- Chrome DevTools Protocol (CDP)
- WebSocket
- screenshot capture

## Files
- `/home/davec/.config/browser-harness/tmp/p-b50483930461/shot.png`
- `/home/davec/.hermes/cache/browser-use/workspace/local-f9d213565e4d34fdedf9f29dcd35d420c407f1283e2746f4025323ec8a15a03a`

_Importance: 4 · Confidence: 1_
