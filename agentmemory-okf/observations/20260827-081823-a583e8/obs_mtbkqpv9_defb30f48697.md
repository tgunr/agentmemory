---
type: file_edit
title: Switch memory provider from agentmemory to builtin in shop config
description: Hermes profile configuration at /Users/davec/.hermes/profiles/shop/config.yaml
resource: agentmemory://observation/obs_mtbkqpv9_defb30f48697
tags: ["configuration file editing", "memory provider configuration", "Hermes profile config", "file_edit"]
timestamp: 2026-08-27T13:44:24.691886+00:00
source: agentmemory
session_id: 20260827_081823_a583e8
importance: 5
confidence: 1
---
# Summary

A patch operation changed the memory provider setting from agentmemory to builtin in the Hermes shop profile configuration. The modification was applied successfully at line 467 of config.yaml, within the memory configuration section. Lint validation passed after the edit.

## Facts
- Replaced provider: agentmemory with provider: builtin using patch mode replace
- File path: /Users/davec/.hermes/profiles/shop/config.yaml
- replace_all was set to true
- Edit succeeded; lint status ok
- Change occurred near line 467, within memory settings block including write_approval, memory_char_limit, user_char_limit, flush_min_turns, nudge_interval

## Concepts
- configuration file editing
- memory provider configuration
- Hermes profile config

## Files
- `/Users/davec/.hermes/profiles/shop/config.yaml`

_Importance: 5 · Confidence: 1_
