---
type: CommandRun
title: Grep Telegram logs reveals API IP failover pattern
description: Searched ~/.hermes/logs/gateway.log for Telegram network events
resource: agentmemory://observation/obs_mx8zrvgy_9d8517a2aaea
tags: ["Telegram API network failover", "sticky IPv4 path", "ConnectError recovery", "hermes gateway logs", "commandrun"]
timestamp: 2026-12-04T13:00:43.666857+00:00
source: agentmemory
session_id: local-0c628ac5f26080359a45c7c82648bc5e2d00c05e60f65ea1fe0d54261b7c2c1d
importance: 4
confidence: 1
---
# Summary

A terminal command searched the Hermes gateway log for Telegram entries. The output shows the Telegram adapter repeatedly failing over between sticky IPv4 API paths 149.154.166.110 and 149.154.167.220 after ConnectError failures, with automatic recovery via the alternate IP. This reveals the network transport's dual-stack failover behavior for the Telegram platform.

## Facts
- Command: grep -iE "telegram" ~/.hermes/logs/gateway.log 2>/dev/null | tail -15
- Log file: ~/.hermes/logs/gateway.log
- Telegram API IPs involved: 149.154.166.110 and 149.154.167.220
- Pattern: sticky IPv4 path with automatic failover on ConnectError('')
- Failover/recovery events occurred on 2026-12-03 and 2026-12-04 between the two IPs
- Exit code 0, status ok, duration 150ms

## Concepts
- Telegram API network failover
- sticky IPv4 path
- ConnectError recovery
- hermes gateway logs

## Files
- `~/.hermes/logs/gateway.log`

_Importance: 4 · Confidence: 1_
