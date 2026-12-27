---
type: CommandRun
title: Patched Hermes WebUI bootstrap failed on Python environment
description: launchctl run exited rc=1 after ~4s
resource: agentmemory://observation/obs_muuuxco8_8c6feb280598
tags: ["launchd bootstrap", "HERMES_WEBUI_PYTHON", "Python virtualenv", "WebUI dependency conflict", "commandrun"]
timestamp: 2026-10-05T06:16:50.020154+00:00
source: agentmemory
session_id: 20261004_225025_0a04a6
importance: 5
confidence: 1
---
# Summary

The patched verification plist ran through launchctl but the Hermes WebUI bootstrap failed during dependency installation because the selected Python cannot import both WebUI dependencies and Hermes Agent. The failure is an environment/configuration issue, not a plist launch failure.

## Facts
- Command removed temporary result/log files, then bootstrapped gui/$(id -u) with /tmp/local.hermes.verify.patched.plist.
- Result file was written after approximately 4 seconds.
- Outcome: exited rc=1.
- Bootstrap error: Python environment cannot import both WebUI dependencies and Hermes Agent.
- Suggested fix: set HERMES_WEBUI_PYTHON to the Hermes Agent venv Python or install WebUI requirements into that environment.

## Concepts
- launchd bootstrap
- HERMES_WEBUI_PYTHON
- Python virtualenv
- WebUI dependency conflict

## Files
- `/tmp/local.hermes.verify.patched.plist`
- `/tmp/hermes-patched-result.json`
- `/tmp/hermes-patched.out.log`
- `/tmp/hermes-patched.err.log`

_Importance: 5 · Confidence: 1_
