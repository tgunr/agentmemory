---
type: CommandRun
title: Checked local Hermes launchd services
description: Verified whether a gateway is already running on this machine
resource: agentmemory://observation/obs_muol17ne_5d82c317b892
tags: ["launchd", "Hermes gateway", "process inspection", "commandrun"]
timestamp: 2026-09-30T20:53:16.920213+00:00
source: agentmemory
session_id: 20260929_130601_fe5560
importance: 3
confidence: 1
---
# Summary

A local check found several Hermes-related launchd services, including a gateway process with PID 75660. No matching hermes serve or tui_gateway process was shown by pgrep in the captured output.

## Facts
- launchctl lists ai.hermes.gateway with PID 75660 and status 75
- launchctl lists ai.hermes.webui with PID 6719, ai.hermes.webui-watchdog, com.davec.hermes.gitautocommit, and ai.hermes.basic-memory-obsidian-backfill
- The pgrep command for hermes serve/tui_gateway produced no visible output

## Concepts
- launchd
- Hermes gateway
- process inspection

_Importance: 3 · Confidence: 1_
