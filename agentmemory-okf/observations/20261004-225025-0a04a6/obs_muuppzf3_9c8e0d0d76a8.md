---
type: CommandRun
title: Hermes WebUI bootstrap Python import errors
description: Diagnosed repeated WebUI startup failures by inspecting logs and the LaunchAgents plist
resource: agentmemory://observation/obs_muuppzf3_9c8e0d0d76a8
tags: ["Python environment conflict", "HERMES_WEBUI_PYTHON", "LaunchAgents plist", "WebUI bootstrap", "Hermes Agent venv", "commandrun"]
timestamp: 2026-10-05T03:51:08.172342+00:00
source: agentmemory
session_id: 20261004_225025_0a04a6
importance: 6
confidence: 1
---
# Summary

A diagnostic command inspected Hermes WebUI logs and its LaunchAgents plist and found a recurring bootstrap error caused by a conflicting Python environment: WebUI dependencies and Hermes Agent cannot both be imported. The likely fix is to point HERMES_WEBUI_PYTHON at the Hermes Agent venv or install WebUI requirements into that environment, though the full log and plist contents were not captured due to output truncation.

## Facts
- webui.error.log tail shows repeated "[bootstrap] ERROR: Python environment cannot import both WebUI dependencies and Hermes Agent."
- The error guidance is to set HERMES_WEBUI_PYTHON to the Hermes Agent venv Python or install the WebUI requirements into that environment.
- The command also checked ~/.hermes/logs/webui.log and ~/Library/LaunchAgents/ai.hermes.webui.plist, but the captured output was truncated before those sections.

## Concepts
- Python environment conflict
- HERMES_WEBUI_PYTHON
- LaunchAgents plist
- WebUI bootstrap
- Hermes Agent venv

## Files
- `~/.hermes/logs/webui.error.log`
- `~/.hermes/logs/webui.log`
- `~/Library/LaunchAgents/ai.hermes.webui.plist`

_Importance: 6 · Confidence: 1_
