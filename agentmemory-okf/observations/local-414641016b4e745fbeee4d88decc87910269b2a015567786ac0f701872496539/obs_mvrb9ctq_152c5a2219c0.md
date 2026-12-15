---
type: CommandRun
title: BMC Power Cycle via IPMI
description: Attempting to recover a hung host
resource: agentmemory://observation/obs_mvrb9ctq_152c5a2219c0
tags: ["BMC power cycle", "IPMI", "Host recovery", "System hang", "commandrun"]
timestamp: 2026-10-27T23:22:41.578746+00:00
source: agentmemory
session_id: local-414641016b4e745fbeee4d88decc87910269b2a015567786ac0f701872496539
importance: 7
confidence: 1
---
# Summary

The host remained network-reachable via ICMP but was unresponsive at the service level. To resolve the hang, a remote power cycle was triggered via IPMI to force a hardware reboot.

## Facts
- The host at 192.168.88.2 responded to ping (UP) despite all services being down.
- The system was determined to be in a hung state after approximately 6 minutes of inactivity.
- The command issued a BMC power cycle using `~/.local/bin/ipmi-power cycle 2`.
- Command output confirmed: "Chassis Power Control: Cycle".

## Concepts
- BMC power cycle
- IPMI
- Host recovery
- System hang

## Files
- `~/.local/bin/ipmi-power`

_Importance: 7 · Confidence: 1_
