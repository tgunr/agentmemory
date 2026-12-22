---
type: CommandRun
title: Inspected Hermes config for kilo/gateway settings
description: grep on ~/.hermes/config.yaml for kilo and gateway references
resource: agentmemory://observation/obs_mwclwxjm_e4a8b644a0e7
tags: ["hermes config", "kilocode provider", "gateway configuration", "commandrun"]
timestamp: 2026-11-11T21:04:07.373422+00:00
source: agentmemory
session_id: local-dd0218555f41343d159c312cfaa5b234baec2524d619034f5405e3290e928332
importance: 5
confidence: 1
---
# Summary

Ran grep to inspect ~/.hermes/config.yaml for kilo and gateway configuration. Found that the kilocode provider points to the Kilo AI gateway endpoint with kilo-auto/efficient as the default model, and gateway-related timeout/refresh settings are defined, with use_gateway enabled in several profile sections.

## Facts
- Config file path: /Users/davec/.hermes/config.yaml
- Kilo provider "kilocode" configured at base_url https://api.kilo.ai/api/gateway (line 712)
- Default kilocode model is kilo-auto/efficient (line 713); models kilo-auto/small and kilo-auto/free also referenced
- API key referenced via ${KILOCODE_API_KEY} env var (line 710)
- Gateway timeout settings: gateway_timeout 1800, gateway_timeout_warning 900, gateway_notify_interval 180, gateway_auto_continue_freshness 3600
- use_gateway set true in multiple sections (lines 1214, 1305, 1330); global use_gateway false at line 148
- gateway section begins at line 327 with dispatch_in_gateway true at line 350

## Concepts
- hermes config
- kilocode provider
- gateway configuration

## Files
- `/Users/davec/.hermes/config.yaml`

_Importance: 5 · Confidence: 1_
