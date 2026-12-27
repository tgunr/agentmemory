---
type: CommandRun
title: Searched Hermes logs for fallback-related entries
description: Ran grep across managed-worker.log, errors.log session 04cb2048, and gateway.log
resource: agentmemory://observation/obs_mxudl27o_28c422b98c02
tags: ["log analysis", "fallback mechanism", "Telegram API", "DNS-over-HTTPS", "grep", "commandrun"]
timestamp: 2026-12-19T12:10:30.132117+00:00
source: agentmemory
session_id: local-e309da6313138da251d3b471a031a88b77a44982b5906762c2858db3eb0e7755
importance: 3
confidence: 1
---
# Summary

A diagnostic grep was run across Hermes log files to investigate fallback behavior. The search revealed Telegram API fallback IP discovery and activation (149.154.166.110) across multiple dates, plus a Local platform send_document fallback warning. No errors were found for session 04cb2048. This matters for understanding fallback path usage in the Hermes messaging system.

## Facts
- Command: grep -a -i "fallback" on ~/.hermes/logs/managed-worker.log, errors.log session 04cb2048, gateway.log
- Telegram adapter auto-discovered fallback IP 149.154.166.110 via DNS-over-HTTPS on 2026-09-24, 2026-10-01, and 2026-11-05
- gateway.log: Local send_document fallback warning for /home/davec/.hermes/cache/scratch/podman_recreate_backup.json
- Stack trace shows repeated _resolve_policy_agent_runtime(self, policy, fallback=fallback, record_notice=record_notice) calls
- errors.log session 04cb2048 had no matching fallback/switch/exhaust/activation entries
- Command succeeded: exit_code 0, status ok, duration 1116ms

## Concepts
- log analysis
- fallback mechanism
- Telegram API
- DNS-over-HTTPS
- grep

## Files
- `~/.hermes/logs/managed-worker.log`
- `~/.hermes/logs/errors.log`
- `~/.hermes/logs/gateway.log`

_Importance: 3 · Confidence: 1_
