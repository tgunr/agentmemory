---
type: CommandRun
title: Restarted ai.hermes.gateway launchd service on pro.local via SSH
description: Remote launchctl kickstart and process verification on macOS host
resource: agentmemory://observation/obs_mvulhacq_7630dc6fc1c2
tags: ["launchd", "launchctl kickstart", "macOS service management", "hermes gateway", "remote SSH execution", "commandrun"]
timestamp: 2026-10-30T06:32:06.307286+00:00
source: agentmemory
session_id: 20261029_233055_974394
importance: 5
confidence: 1
---
# Summary

The agent remotely restarted the ai.hermes.gateway launchd service on pro.local using launchctl kickstart -k, then verified the service appeared in launchctl list and confirmed two gateway-related processes were active: an osascript JavaScript process and a Python 3.14 interpreter from the local hermes toolchain. The command was flagged as potentially disruptive because it kills running agents, but was auto-approved.

## Facts
- Executed over SSH on host pro.local
- Ran launchctl kickstart -k gui/$(id -u)/ai.hermes.gateway to restart the per-user GUI service
- launchctl list showed: 43568\t-15\tai.hermes.gateway
- pgrep found PID 43568 running /usr/bin/osascript -l JavaScript and PID 43574 running /Users/davec/.hermes/tools/python-3.14.9+202****1021-darwin-arm64/bin/python3
- Command exit code was 0
- Flagged as stop/restart hermes launchd service (kills running agents) and auto-approved by smart approval

## Concepts
- launchd
- launchctl kickstart
- macOS service management
- hermes gateway
- remote SSH execution

## Files
- `/Users/davec/.hermes/tools/python-3.14.9+202****1021-darwin-arm64/bin/python3`

_Importance: 5 · Confidence: 1_
