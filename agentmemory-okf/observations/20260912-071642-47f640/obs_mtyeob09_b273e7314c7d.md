---
type: discovery
title: DevToolsActivePort found for Hermes Electron app
description: CDP endpoint available for live localStorage inspection
resource: agentmemory://observation/obs_mtyeob09_b273e7314c7d
tags: ["Electron DevTools Protocol", "CDP localStorage inspection", "discovery"]
timestamp: 2026-09-12T13:13:16.462223+00:00
source: agentmemory
session_id: 20260912_071642_47f640
importance: 6
confidence: 1
---
# Summary

The executed code checked the Hermes Electron DevTools port file and confirmed an active DevTools endpoint. This provides a reliable CDP path to inspect the running app's localStorage instead of parsing LevelDB directly.

## Facts
- DevTools port file exists at /Users/davec/Library/Application Support/Hermes/DevToolsActivePort
- Debug port is 9333
- Browser WebSocket path is /devtools/browser/35633577-6616-4740-9f46-93e83fc7b4e4

## Concepts
- Electron DevTools Protocol
- CDP localStorage inspection

## Files
- `/Users/davec/Library/Application Support/Hermes/DevToolsActivePort`

_Importance: 6 · Confidence: 1_
