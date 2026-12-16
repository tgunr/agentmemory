---
type: CommandRun
title: Restart Hermes WebUI service
description: Restarting launchd service via launchctl
resource: agentmemory://observation/obs_mufc5rzy_25d5b266b61a
tags: ["launchd", "service restart", "macOS service management", "commandrun"]
timestamp: 2026-09-24T09:34:57.784790+00:00
source: agentmemory
session_id: 20260922_110052_a3f553
importance: 5
confidence: 1
---
# Summary

The Hermes WebUI service was restarted by stopping and then starting the ai.hermes.webui launchd service. This was likely done to apply changes or clear the running state of the WebUI agents.

## Facts
- Command executed: launchctl stop ai.hermes.webui && launchctl start ai.hermes.webui
- Exit code: 0
- The command required and received user approval

## Concepts
- launchd
- service restart
- macOS service management

_Importance: 5 · Confidence: 1_
