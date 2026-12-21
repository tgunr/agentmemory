---
type: file_edit
title: Switch memory provider from agentmemory to builtin in Hermes config
description: /Users/davec/.hermes/profiles/cc/config.yaml
resource: agentmemory://observation/obs_mtbkqntd_1a4aa8fbc21f
tags: ["configuration file editing", "memory provider selection", "Hermes profile config", "file_edit"]
timestamp: 2026-08-27T13:44:22.031331+00:00
source: agentmemory
session_id: 20260827_081823_a583e8
importance: 5
confidence: 1
---
# Summary

A patch tool was used to modify the Hermes profile configuration, switching the memory provider from agentmemory to builtin. The edit was applied successfully with lint passing, indicating the configuration remains valid after the provider switch.

## Facts
- Replaced "provider: agentmemory" with "provider: builtin" using replace_all mode
- Change occurred at line 466 of /Users/davec/.hermes/profiles/cc/config.yaml
- Lint check passed with status "ok" and no output
- Resolved path confirms the file: /Users/davec/.hermes/profiles/cc/config.yaml

## Concepts
- configuration file editing
- memory provider selection
- Hermes profile config

## Files
- `/Users/davec/.hermes/profiles/cc/config.yaml`

_Importance: 5 · Confidence: 1_
