---
type: CommandRun
title: Enable agentmemory_observer hermes plugin
description: Worker profile config updated, plugin active in gateway
resource: agentmemory://observation/obs_muurz5cr_8be27298c6df
tags: ["hermes plugin", "agentmemory_observer", "worker profile config", "commandrun"]
timestamp: 2026-10-05T04:54:14.998553+00:00
source: agentmemory
session_id: 20261004_233515_2ac5e9
importance: 5
confidence: 1
---
# Summary

The agentmemory_observer plugin was successfully enabled for the hermes worker profile. It is listed as enabled (v1.0.0) and the worker config file was updated with the plugins block. It takes effect on the next session, though the gateway reloaded hooks immediately.

## Facts
- Ran `hermes -p worker plugins enable agentmemory_observer`; output: "Plugin agentmemory_observer enabled. Takes effect on next session."
- Gateway reloaded plugins — active in running gateway now: hooks
- Plugin list shows: agentmemory_observer | enabled | 1.0.0 | Automatically sends | user |
- ~/.hermes/profiles/worker/config.yaml lines 191-194: plugins block with enabled: [agentmemory_observer], disabled: []
- Exit code 0, no error

## Concepts
- hermes plugin
- agentmemory_observer
- worker profile config

## Files
- `~/.hermes/profiles/worker/config.yaml`

_Importance: 5 · Confidence: 1_
