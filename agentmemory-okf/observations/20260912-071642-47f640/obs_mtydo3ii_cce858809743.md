---
type: CommandRun
title: Check hermes model config and KiloUsageBar launch agent
description: Inspect model settings, temp dir, and launchd plist
resource: agentmemory://observation/obs_mtydo3ii_cce858809743
tags: ["hermes config", "launchd plist", "llamacpp provider", "commandrun"]
timestamp: 2026-09-12T12:45:07.143643+00:00
source: agentmemory
session_id: 20260912_071642_47f640
importance: 3
confidence: 1
---
# Summary

Inspected the hermes model configuration and the KiloUsageBar launchd setup. Model is Qwen3.5-0.8B-BF16 via llamacpp. The /tmp/KiloUsageBar directory is absent, and hermes reports a stale-gateway warning from a prior update.

## Facts
- hermes model.default is Qwen3.5-0.8B-BF16
- hermes model.provider is llamacpp
- hermes warns a previous update did not restart gateways (mixed sys.modules)
- /tmp/KiloUsageBar directory does not exist
- Launch agent plist exists at ~/Library/LaunchAgents/com.davec.kilousagebar.plist
- Plist runs /Users/davec/.hermes/scripts/KiloUsageBar at load, KeepAlive true, logs to /tmp/kilousagebar.log

## Concepts
- hermes config
- launchd plist
- llamacpp provider

## Files
- `~/Library/LaunchAgents/com.davec.kilousagebar.plist`

_Importance: 3 · Confidence: 1_
