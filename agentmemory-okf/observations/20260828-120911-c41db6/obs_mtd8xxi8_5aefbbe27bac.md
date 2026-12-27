---
type: CommandRun
title: Chrome DevTools WebSocket connection rejected with 403 Forbidden
description: execute_code Python script failed to connect to Chrome CDP on localhost:9333
resource: agentmemory://observation/obs_mtd8xxi8_5aefbbe27bac
tags: ["Chrome DevTools Protocol (CDP)", "WebSocket remote debugging", "--remote-allow-origins Chrome flag", "DOM scraping via Runtime.evaluate", "commandrun"]
timestamp: 2026-08-28T17:49:38.140435+00:00
source: agentmemory
session_id: 20260828_120911_c41db6
importance: 5
confidence: 1
---
# Summary

A Python script attempted to connect to Chrome's remote debugging interface on port 9333 via the DevTools Protocol. It successfully enumerated targets and found a page, but the WebSocket handshake to the page's debugger URL was rejected with HTTP 403 because Chrome was not launched with --remote-allow-origins permitting the 127.0.0.1:9333 origin. The script's goal was to inject JavaScript and scrape visible DOM elements matching specific text patterns, but the connection blocker prevented any page interaction.

## Facts
- Python script fetched Chrome DevTools targets from http://127.0.0.1:9333/json and selected a page target
- websocket.create_connection to page["webSocketDebuggerUrl"] raised WebSocketBadStatusException: Handshake status 403 Forbidden
- Chrome rejected the WebSocket connection because it was not launched with --remote-allow-origins for the http://127.0.0.1:9333 origin
- Suggested fix from error: launch Chrome with --remote-allow-origins=http://127.0.0.1:9333 or --remote-allow-origins=*
- Script intended to evaluate JS in the page to find visible DOM elements matching GW-MOUNT-HERE, TEST-SWITCHER-BUTTON, NESTED-PLACEHOLDER, connection-switcher, or "This device"
- Execution duration was 19.23 seconds including a 4-second sleep; exit code 0 despite the exception
- Script path: /private/tmp/hermes_exec_7ac4f0b5c20d/script.py; Python 3.13.2 at /Users/davec/.pyenv/versions/3.13.2/

## Concepts
- Chrome DevTools Protocol (CDP)
- WebSocket remote debugging
- --remote-allow-origins Chrome flag
- DOM scraping via Runtime.evaluate

## Files
- `/private/tmp/hermes_exec_7ac4f0b5c20d/script.py`
- `/Users/davec/.pyenv/versions/3.13.2/lib/python3.13/site-packages/websocket/_core.py`

_Importance: 5 · Confidence: 1_
