---
type: file_edit
title: Change memory provider from agentmemory to builtin
description: /Users/davec/.hermes/profiles/ollama/config.yaml
resource: agentmemory://observation/obs_mtbkqm44_1aee76bc96c2
tags: ["memory provider configuration", "agent memory", "config.yaml", "file_edit"]
timestamp: 2026-08-27T13:44:19.825841+00:00
source: agentmemory
session_id: 20260827_081823_a583e8
importance: 5
confidence: 1
---
# Summary

The patch tool updated the memory provider setting in the ollama profile config.yaml, switching from "agentmemory" to "builtin". This changes which memory backend the profile uses for conversation memory management. The edit succeeded with lint passing.

## Facts
- Replaced "provider: agentmemory" with "provider: builtin" in config.yaml
- Change applied at line 453 (context around line 450)
- lint status: ok
- resolved path: /Users/davec/.hermes/profiles/ollama/config.yaml
- replace_all: true

## Concepts
- memory provider configuration
- agent memory
- config.yaml

## Files
- `/Users/davec/.hermes/profiles/ollama/config.yaml`

_Importance: 5 · Confidence: 1_
