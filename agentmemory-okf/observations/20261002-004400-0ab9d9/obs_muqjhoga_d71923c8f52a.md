---
type: CommandRun
title: Checked macOS launchd services for Hermes/davec
description: Ran launchctl list + print to inspect Hermes gateway and related services
resource: agentmemory://observation/obs_muqjhoga_d71923c8f52a
tags: ["launchd", "macOS services", "Hermes gateway", "keepalive", "commandrun"]
timestamp: 2026-10-02T05:45:38.312249+00:00
source: agentmemory
session_id: 20261002_004400_0ab9d9
importance: 5
confidence: 1
---
# Summary

Inspected user launchd agents matching Hermes and davec patterns. Several Hermes services are active, while ai.hermes.gateway (PID 75660) shows exit code 75 indicating it terminated with an error. The keepalive/program query for com.davec.hermes-gateway returned no output, suggesting the service plist may not be loaded or does not define those keys.

## Facts
- ai.hermes.webui-watchdog: not running (- 0)
- ai.hermes.webui: PID 6719, not running (0)
- com.davec.ollama-lan: not running (- 1)
- com.davec.kilousagebar: PID 57908
- com.davec.hermes.gitautocommit: PID 6695
- com.davec.fm-serve: PID 6721
- ai.hermes.gateway: PID 75660, exit code 75 (crashed/stopped with error)
- com.davec.setenv-hf: not running (- 0)
- ai.hermes.basic-memory-obsidian-backfill: PID 6726
- application.com.nousresearch.hermes.862439747.862441507: PID 81326
- launchctl print for com.davec.hermes-gateway KeepAlive/Program/hermes returned empty output

## Concepts
- launchd
- macOS services
- Hermes gateway
- keepalive

## Files
- `/dev/null`

_Importance: 5 · Confidence: 1_
