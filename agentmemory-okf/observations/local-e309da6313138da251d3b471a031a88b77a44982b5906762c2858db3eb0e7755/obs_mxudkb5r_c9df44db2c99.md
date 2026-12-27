---
type: Search
title: Inspected fallback_providers in Hermes config and profile overlays
description: grep command run in ~/.hermes to view fallback provider chains
resource: agentmemory://observation/obs_mxudkb5r_c9df44db2c99
tags: ["fallback_providers", "Hermes config profile overlays", "configuración de perfiles Hermes", "search"]
timestamp: 2026-12-19T12:09:55.071432+00:00
source: agentmemory
session_id: local-e309da6313138da251d3b471a031a88b77a44982b5906762c2858db3eb0e7755
importance: 5
confidence: 1
---
# Summary

A terminal search was run to inspect fallback_providers configuration across the Hermes base config and its profile overlays. The command revealed different fallback chains per profile, with systems disabling fallbacks entirely via an empty list. This matters because fallback ordering determines provider failover behavior across deployment contexts.

## Facts
- Main config.yaml defines fallback_providers: subq (subq-savant-latest) and kilocode (kilo-auto/efficient)
- Profile overlays present: ctc, default, free, systems
- ctc profile fallback_providers: openrouter, subq
- free profile fallback_providers: nous (hermes-3-llama-3.1-405b:free), openrouter (nousresearch/hermes-3-llama-3.1-405b:free), kilocode (subquadratic/subq-savant-1.4)
- systems profile fallback_providers: [] (empty)
- Command completed successfully with exit_code 0

## Concepts
- fallback_providers
- Hermes config profile overlays
- configuración de perfiles Hermes

## Files
- `/home/davec/.hermes/config.yaml`
- `/home/davec/.hermes/profiles/ctc/config.yaml`
- `/home/davec/.hermes/profiles/free/config.yaml`
- `/home/davec/.hermes/profiles/systems/config.yaml`

_Importance: 5 · Confidence: 1_
