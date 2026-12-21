---
type: file_edit
title: Change memory provider from agentmemory to builtin
description: /Users/davec/.hermes/profiles/develop/config.yaml
resource: agentmemory://observation/obs_mtbkqmml_cc6948ee415d
tags: ["configuration patch", "memory provider", "file_edit"]
timestamp: 2026-08-27T13:44:20.491094+00:00
source: agentmemory
session_id: 20260827_081823_a583e8
importance: 5
confidence: 1
---
# Summary

A patch operation updated the memory provider setting in the Hermes develop profile config, switching from agentmemory to builtin. The change was applied at line 472 and passed lint validation successfully.

## Facts
- Replaced "provider: agentmemory" with "provider: builtin" at line 472
- Patch mode was replace with replace_all: true
- Lint validation passed with status ok
- Resolved path: /Users/davec/.hermes/profiles/develop/config.yaml

## Concepts
- configuration patch
- memory provider

## Files
- `/Users/davec/.hermes/profiles/develop/config.yaml`

_Importance: 5 · Confidence: 1_
