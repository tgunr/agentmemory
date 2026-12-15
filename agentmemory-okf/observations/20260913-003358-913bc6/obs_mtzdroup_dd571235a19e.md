---
type: discovery
title: Search for Kilo/Kilocode references in .hermes directory
description: Grep results for Kilo usage, model configurations, and agent memory logs
resource: agentmemory://observation/obs_mtzdroup_dd571235a19e
tags: ["API gateway configuration", "Model tiering", "Agent memory integration", "Kilo Code", "kilocode", "discovery"]
timestamp: 2026-09-13T05:35:40.928741+00:00
source: agentmemory
session_id: 20260913_003358_913bc6
importance: 5
confidence: 1
---
# Summary

The user performed a recursive grep across the ~/.hermes directory to identify all mentions of Kilo, Kilocode, and related models. The results reveal configuration details for the Kilo Code provider, including API endpoints, model tiers, and historical session logs in the debug logs.

## Facts
- Kilo Code gateway API endpoint is https://api.kilo.ai/api/gateway
- Kilo Code uses an environment variable ${KILOCODE_API_KEY} for authentication
- Available Kilo models include kilo-auto/free, kilo-auto/efficient, and kilo-auto/balanced
- Agent memory logs show sessions related to 'Kilo Code Gateway Authorization Check' and 'KiloCode memory feature'
- Configuration exists in multiple backup files, including config.yaml.corrupt and config.yaml.bak

## Concepts
- API gateway configuration
- Model tiering
- Agent memory integration
- Kilo Code
- kilocode

## Files
- `~/.hermes/agentmemory_observer_debug.log`
- `~/.hermes/config.yaml.corrupt.20260827-094143.bak`
- `~/.hermes/config.yaml.bak.20260822_071007`
- `~/.hermes/config.yaml.bak.20260822_071054`

_Importance: 5 · Confidence: 1_
