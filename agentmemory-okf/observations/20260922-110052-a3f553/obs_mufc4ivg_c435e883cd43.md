---
type: CommandRun
title: List running Hermes services
description: Checking active launchd services related to Hermes
resource: agentmemory://observation/obs_mufc4ivg_c435e883cd43
tags: ["launchd services", "process management", "Hermes ecosystem", "commandrun"]
timestamp: 2026-09-24T09:33:59.305802+00:00
source: agentmemory
session_id: 20260922_110052_a3f553
importance: 4
confidence: 1
---
# Summary

The user executed a grep command to identify all active Hermes-related services running on the system. This reveals the current service architecture and indicates that the gateway service might be experiencing issues due to its exit status.

## Facts
- Detected multiple active Hermes processes via launchctl
- Processes include: ai.hermes.webui-watchdog, ai.hermes.webui, com.davec.hermes.gitautocommit, ai.hermes.gateway, ai.hermes.basic-memory-obsidian-backfill, and application.com.nousresearch.hermes
- ai.hermes.gateway is running with a non-zero exit status (1)

## Concepts
- launchd services
- process management
- Hermes ecosystem

_Importance: 4 · Confidence: 1_
