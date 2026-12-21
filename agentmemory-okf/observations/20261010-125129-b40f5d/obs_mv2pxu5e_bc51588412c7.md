---
type: CommandRun
title: Read Chrome DevTools ActivePort and query browser target list
description: Diagnostic check of Hermes DevToolsActivePort to locate the Chrome DevTools Protocol endpoint
resource: agentmemory://observation/obs_mv2pxu5e_bc51588412c7
tags: ["Chrome DevTools Protocol", "CDP", "DevToolsActivePort", "remote debugging port", "browser target list", "commandrun"]
timestamp: 2026-10-10T18:19:23.997265+00:00
source: agentmemory
session_id: 20261010_125129_b40f5d
importance: 3
confidence: 1
---
# Summary

The terminal command read the Hermes DevToolsActivePort file and queried the local Chrome DevTools Protocol endpoint to discover available browser targets. It confirmed the active debugging port is 9333 and returned the browser WebSocket/HTTP target identifier. This information is useful for automating or inspecting the browser via CDP.

## Facts
- ~/Library/Application Support/Hermes/DevToolsActivePort contains the port number 9333
- curl to http://127.0.0.1:9333/json/list returned the browser target path /devtools/browser/35633577-6616-4740-9f46-93e83fc7b4e4
- Command exited with code 0 and no error output

## Concepts
- Chrome DevTools Protocol
- CDP
- DevToolsActivePort
- remote debugging port
- browser target list

## Files
- `~/Library/Application Support/Hermes/DevToolsActivePort`

_Importance: 3 · Confidence: 1_
