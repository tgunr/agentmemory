---
type: CommandRun
title: Kickstarted ai.hermes.gateway launchd service
description: macOS terminal via launchctl
resource: agentmemory://observation/obs_mtbmwn7i_9ac71e0f971a
tags: ["launchd", "launchctl kickstart", "macOS service management", "commandrun"]
timestamp: 2026-08-27T14:45:00.412015+00:00
source: agentmemory
session_id: 20260827_085705_bbafaa
importance: 5
confidence: 1
---
# Summary

Located the hermes gateway launchd label via launchctl list, confirmed ai.hermes.gateway was running under PID 4454 with exit status -9, then successfully kicked it using launchctl kickstart without a domain prefix, exit code 0.

## Facts
- launchctl list shows ai.hermes.gateway running with PID 4454 and status -9
- Other hermes services present: ai.hermes.webui-watchdog, ai.hermes.webui, com.davec.hermes.gitautocommit
- launchctl kickstart -k gui/$(id -u)/ai.hermes.gateway exited with code 0
- Command was flagged as stop/restart hermes launchd service and auto-approved by smart approval

## Concepts
- launchd
- launchctl kickstart
- macOS service management

_Importance: 5 · Confidence: 1_
