---
type: CommandRun
title: Inspected Hermes profile route types across all profiles
description: Verified route type configuration in ~/.hermes/profiles/*/config.yaml
resource: agentmemory://observation/obs_mt4iglor_5f81e0d4328c
tags: ["Hermes profiles configuration", "route type slash", "~/.hermes/profiles config.yaml", "commandrun"]
timestamp: 2026-08-22T15:06:10.247354+00:00
source: agentmemory
session_id: 20260822_095657_6e74af
importance: 4
confidence: 1
---
# Summary

Ran a terminal command to inspect Hermes profile configurations, checking type fields in shop and systems profiles and confirming route type across all profiles. All profiles consistently route with type slash, while shop and systems also define additional exec-type routes. This verifies uniform route configuration across the Hermes profile set.

## Facts
- All 8 profiles (ai, cc, default, develop, ollama, personal, ranch, shop, systems) have route type = slash
- shop profile config.yaml contains type entries: slash at line 611, exec at lines 615-635
- systems profile config.yaml contains type entries: slash at line 606, exec at line 610
- Command used awk to parse route type from each profile's config.yaml
- Exit code was 0 with no errors

## Concepts
- Hermes profiles configuration
- route type slash
- ~/.hermes/profiles config.yaml

## Files
- `~/.hermes/profiles/shop/config.yaml`
- `~/.hermes/profiles/systems/config.yaml`
- `~/.hermes/profiles/ai/config.yaml`
- `~/.hermes/profiles/cc/config.yaml`
- `~/.hermes/profiles/default/config.yaml`
- `~/.hermes/profiles/develop/config.yaml`
- `~/.hermes/profiles/ollama/config.yaml`
- `~/.hermes/profiles/personal/config.yaml`
- `~/.hermes/profiles/ranch/config.yaml`

_Importance: 4 · Confidence: 1_
