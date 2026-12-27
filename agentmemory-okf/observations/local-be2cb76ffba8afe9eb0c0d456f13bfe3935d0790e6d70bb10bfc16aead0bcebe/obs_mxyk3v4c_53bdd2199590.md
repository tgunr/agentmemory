---
type: CommandRun
title: Inspected Hermes gateway LaunchAgent plist and log files
description: Terminal command run on user device to check logs and plist configuration
resource: agentmemory://observation/obs_mxyk3v4c_53bdd2199590
tags: ["macOS LaunchAgent plist", "Hermes gateway", "launchd supervision", "hermes-cli", "commandrun"]
timestamp: 2026-12-22T10:24:09.804735+00:00
source: agentmemory
session_id: local-be2cb76ffba8afe9eb0c0d456f13bfe3935d0790e6d70bb10bfc16aead0bcebe
importance: 5
confidence: 1
---
# Summary

A terminal command was executed to grep Hermes log files for specific error patterns and to print the ai.hermes.gateway LaunchAgent plist. No log matches were found. The plist reveals the gateway is supervised by launchd, runs at load, restarts on unsuccessful exit, and delegates to hermes CLI with external supervisor mode.

## Facts
- Tool: terminal, task_id local-be2cb76ffba8afe9eb0c0d456f13bfe3935d0790e6d70bb10bfc16aead0bcebe, duration 197ms, exit_code 0
- Command searched /Users/davec/.hermes/logs/errors.log and tui_gateway_crash.log for "t_e558747b" or "Permission denied"; no matches found
- plist at ~/Library/LaunchAgents/ai.hermes.gateway.plist has Label ai.hermes.gateway, RunAtLoad true, KeepAlive SuccessfulExit false, ThrottleInterval 30, ExitTimeOut 60
- HERMES_HOME set to /Users/davec/.hermes; HERMES_SUPERVISED_CHILD set to 1
- LaunchAgent runs hermes gateway run via osascript JavaScript, logging to /Users/davec/.hermes/logs/gateway.log and gateway.error.log

## Concepts
- macOS LaunchAgent plist
- Hermes gateway
- launchd supervision
- hermes-cli

## Files
- `/Users/davec/.hermes/logs/errors.log`
- `/Users/davec/.hermes/logs/tui_gateway_crash.log`
- `/Users/davec/Library/LaunchAgents/ai.hermes.gateway.plist`
- `/Users/davec/.hermes/logs/gateway.log`
- `/Users/davec/.hermes/logs/gateway.error.log`

_Importance: 5 · Confidence: 1_
