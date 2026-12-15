---
type: discovery
title: Investigate Desktop App processes and source code
description: Searching for autocomplete command sources and checking running Hermes processes
resource: agentmemory://observation/obs_mtf7se5o_4bc901c6ba07
tags: ["macOS app bundle", "process inspection", "autocomplete command source", "discovery"]
timestamp: 2026-08-30T02:52:52.520317+00:00
source: agentmemory
session_id: 20260829_214417_383d1e
importance: 4
confidence: 1
---
# Summary

The agent attempted to locate the source code for autocomplete command lists and verify the running state of the Hermes desktop application. It confirmed that the desktop app is currently running from a release build in the .hermes directory and identified several active Python and Electron-based processes.

## Facts
- grep for quick command patterns (quick_commands, quickCommand, etc.) in hermes-agent/web/src returned no immediate results in the head output.
- The desktop application is located at ~/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app
- Active processes include Hermes Helper (Renderer), Hermes Helper (GPU), and multiple hermes-cli/hermes serve instances.
- Hermes Desktop is running as a macOS application bundle.

## Concepts
- macOS app bundle
- process inspection
- autocomplete command source

## Files
- `~/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app`
- `~/.hermes/hermes-agent/web/src`

_Importance: 4 · Confidence: 1_
