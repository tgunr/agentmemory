---
type: file_edit
title: Changed memory provider from agentmemory to builtin
description: Hermes config profile default updated via patch replace
resource: agentmemory://observation/obs_mtbkqodr_6e1ea187af76
tags: ["configuration management", "memory provider", "patch replace operation", "プロバイダ変更", "file_edit"]
timestamp: 2026-08-27T13:44:22.765863+00:00
source: agentmemory
session_id: 20260827_081823_a583e8
importance: 5
confidence: 1
---
# Summary

A patch operation replaced the memory provider value from "agentmemory" to "builtin" in the Hermes default profile configuration. The change was applied successfully with no lint errors, switching the memory backend implementation used by the system.

## Facts
- File modified: /Users/davec/.hermes/profiles/default/config.yaml
- Setting changed: provider: agentmemory -> provider: builtin
- Patch mode: replace, replace_all: true
- Lint status: ok
- Line 92 affected in config.yaml

## Concepts
- configuration management
- memory provider
- patch replace operation
- プロバイダ変更

## Files
- `/Users/davec/.hermes/profiles/default/config.yaml`

_Importance: 5 · Confidence: 1_
