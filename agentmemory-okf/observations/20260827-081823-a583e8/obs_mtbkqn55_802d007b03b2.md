---
type: file_edit
title: Switch memory provider from agentmemory to builtin
description: Hermes AI profile config.yaml updated at line 113
resource: agentmemory://observation/obs_mtbkqn55_802d007b03b2
tags: ["Hermes AI config", "memory provider configuration", "agentmemory", "builtin provider", "file_edit"]
timestamp: 2026-08-27T13:44:21.159495+00:00
source: agentmemory
session_id: 20260827_081823_a583e8
importance: 5
confidence: 1
---
# Summary

The Hermes AI profile configuration was edited to switch the memory provider from agentmemory to builtin. The patch applied successfully at line 113 of config.yaml with no lint errors. This changes the backing provider used for AI memory storage in the profile.

## Facts
- File modified: /Users/davec/.hermes/profiles/ai/config.yaml
- Changed: provider field from agentmemory to builtin at line 113
- Patch mode: replace, replace_all: true
- Result: success, lint status ok

## Concepts
- Hermes AI config
- memory provider configuration
- agentmemory
- builtin provider

## Files
- `/Users/davec/.hermes/profiles/ai/config.yaml`

_Importance: 5 · Confidence: 1_
