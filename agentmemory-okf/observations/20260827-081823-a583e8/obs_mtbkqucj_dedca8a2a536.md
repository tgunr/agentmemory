---
type: file_edit
title: Switch memory provider from agentmemory to builtin in system config
description: /Users/davec/.hermes/profiles/systems/config.yaml
resource: agentmemory://observation/obs_mtbkqucj_dedca8a2a536
tags: ["configuration patch", "memory provider", "YAML config", "Hermes system profile", "file_edit"]
timestamp: 2026-08-27T13:44:30.497000+00:00
source: agentmemory
session_id: 20260827_081823_a583e8
importance: 4
confidence: 1
---
# Summary

A patch edit changed the memory provider setting in the Hermes system profile YAML from "agentmemory" to "builtin". The replacement applied to all occurrences at line 493 and passed lint validation, reconfiguring the backend memory provider for this system profile.

## Facts
- Replaced "provider: agentmemory" with "provider: builtin" at line 493
- replace_all was true, targeting all occurrences
- Patch succeeded with lint status "ok"
- Only file modified: /Users/davec/.hermes/profiles/systems/config.yaml

## Concepts
- configuration patch
- memory provider
- YAML config
- Hermes system profile

## Files
- `/Users/davec/.hermes/profiles/systems/config.yaml`

_Importance: 4 · Confidence: 1_
