---
type: CommandRun
title: Check Hermes process and gateway status
description: Investigating Hermes running processes and gateway health
resource: agentmemory://observation/obs_mxnftiin_7cdba8799bfd
tags: ["Hermes Agent", "gateway status", "sys.modules mismatch", "SSH lifecycle", "credential sharing", "commandrun"]
timestamp: 2026-12-14T15:38:40.511568+00:00
source: agentmemory
session_id: local-c42f16385ea7b8aca2700353981a217f7652d0652099c5f194770fe853b8ef3d
importance: 5
confidence: 1
---
# Summary

The user ran diagnostic commands to check for running Hermes processes, log tails, and gateway status. The output reveals a mismatch between local and remote versions and highlights a need to restart the gateway following an update and a credential conflict in Telegram configuration.

## Facts
- pgrep for "MacOS/[H]ermes" returned rc=1 (not running via that specific pattern).
- Hermes Agent v1.0.3 is running locally on Darwin/arm64.
- Hermes Agent v0.23.6 is running on a remote Linux/x86_64 platform.
- Gateway is running (PID: 92365) but is not running as a system service.
- Warning: A previous update occurred but the gateway was not restarted, potentially causing mixed sys.modules.
- Warning: Multiple profiles (cc, designer) are sharing the same Telegram credentials.

## Concepts
- Hermes Agent
- gateway status
- sys.modules mismatch
- SSH lifecycle
- credential sharing

## Files
- `~/.hermes/logs/desktop.log`

_Importance: 5 · Confidence: 1_
