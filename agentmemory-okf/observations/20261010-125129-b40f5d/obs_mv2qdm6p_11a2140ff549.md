---
type: CommandRun
title: Node CDP verification script failed due to ESM scope
description: Verification of desktop app via localhost:9333 failed immediately.
resource: agentmemory://observation/obs_mv2qdm6p_11a2140ff549
tags: ["Node.js ESM", "CommonJS require", "Chrome DevTools Protocol", "WebSocket debugging", "desktop app verification", "commandrun"]
timestamp: 2026-10-10T18:31:40.173652+00:00
source: agentmemory
session_id: 20261010_125129_b40f5d
importance: 3
confidence: 1
---
# Summary

A Node.js script was run to verify the desktop application through the Chrome DevTools Protocol on localhost:9333. It failed immediately because the .mjs file was treated as an ES module, making CommonJS require unavailable. The fix is to use import syntax or run the script as CommonJS with a .cjs extension.

## Facts
- Command ran from /Users/davec/.hermes/hermes-agent/apps/desktop and created /tmp/hermes-verify-cdp.mjs.
- The script was intended to query http://127.0.0.1:9333/json/list, connect via WebSocket, and use Runtime.evaluate on a file:// page to inspect title, URL, last 1200 characters of body text, and statusbar elements.
- Execution failed with ReferenceError: require is not defined in ES module scope at line 1 of /tmp/hermes-verify-cdp.mjs.
- Node.js v26.7.0 reported the error and the command exited with code 1.

## Concepts
- Node.js ESM
- CommonJS require
- Chrome DevTools Protocol
- WebSocket debugging
- desktop app verification

## Files
- `/tmp/hermes-verify-cdp.mjs`

_Importance: 3 · Confidence: 1_
