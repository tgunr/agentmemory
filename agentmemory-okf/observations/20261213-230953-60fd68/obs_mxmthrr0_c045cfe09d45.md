---
type: CommandRun
title: Inspect Hermes profile and gateway connections
description: Analyzing ~/.hermes configuration files
resource: agentmemory://observation/obs_mxmthrr0_c045cfe09d45
tags: ["YAML configuration", "SSH gateway", "JSON configuration", "ui_meta", "commandrun"]
timestamp: 2026-12-14T05:13:41.052342+00:00
source: agentmemory
session_id: 20261213_230953_60fd68
importance: 4
confidence: 1
---
# Summary

Executed grep and python commands to inspect the Hermes configuration. Identified UI metadata for bots and mapped the available SSH gateway connections (pve and pro).

## Facts
- profile.yaml contains ui_meta with color '#f2f200' for 'hermes-bots'
- gateway-connections.json defines three connections: local, pve (ssh, 10.1.2.1), and pro (ssh, 192.168.88.128)
- The current gateway revision is 418

## Concepts
- YAML configuration
- SSH gateway
- JSON configuration
- ui_meta

## Files
- `~/.hermes/profile.yaml`
- `~/.hermes/gateway-connections.json`

_Importance: 4 · Confidence: 1_
