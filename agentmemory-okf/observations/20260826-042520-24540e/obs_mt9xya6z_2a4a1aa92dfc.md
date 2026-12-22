---
type: CommandRun
title: Inspected launchd plist and webui bootstrap configuration
description: Terminal command run to examine hermes-webui launchd setup and running process
resource: agentmemory://observation/obs_mt9xya6z_2a4a1aa92dfc
tags: ["launchd", "LaunchAgents", "hermes-webui", "bootstrap.py", "HERMES_WEBUI_STATE_DIR", "macOS", "commandrun"]
timestamp: 2026-08-26T10:18:40.281339+00:00
source: agentmemory
session_id: 20260826_042520_24540e
importance: 4
confidence: 1
---
# Summary

Inspected the launchd configuration and running process for hermes-webui to understand deployment paths and state directory defaults. Found both the main plist and a watchdog plist, confirmed bootstrap.py is the launch target launched from /Users/davec/hermes-webui, and identified that the running server.py process is the actual webui process. The bootstrap logic resolves HERMES_WEBUI_STATE_DIR from environment variables with a fallback to ~/.hermes/webui.

## Facts
- Two launchd plists exist: ai.hermes.webui-watchdog.plist and ai.hermes.webui.plist
- ai.hermes.webui.plist ProgramArguments: /Users/davec/.venv/bin/python3, /Users/davec/hermes-webui/bootstrap.py, --no-browser
- ai.hermes.webui.plist WorkingDirectory: /Users/davec/hermes-webui
- Running webui process PID 1292: /Users/davec/.venv/bin/python3 /Users/davec/hermes-webui/server.py
- bootstrap.py default HERMES_WEBUI_STATE_DIR resolves to $HERMES_WEBUI_STATE_DIR or $HERMES_HOME/webui or ~/.hermes/webui
- bootstrap.py sets HERMES_WEBUI_HOST, HERMES_WEBUI_PORT, HERMES_WEBUI_STATE_DIR, and HERMES_WEBUI_AGENT_DIR environment variables

## Concepts
- launchd
- LaunchAgents
- hermes-webui
- bootstrap.py
- HERMES_WEBUI_STATE_DIR
- macOS

## Files
- `/Users/davec/Library/LaunchAgents/ai.hermes.webui.plist`
- `/Users/davec/Library/LaunchAgents/ai.hermes.webui-watchdog.plist`
- `/Users/davec/hermes-webui/bootstrap.py`
- `/Users/davec/hermes-webui/server.py`

_Importance: 4 · Confidence: 1_
