---
type: file_edit
title: Expanded Hermes config 'am' command definition
description: patch applied to /Users/davec/.hermes/config.yaml
resource: agentmemory://observation/obs_mt4j140d_4acf078e234a
tags: ["YAML configuration editing", "patch tool", "Hermes agent config", "file_edit"]
timestamp: 2026-08-22T15:22:07.115558+00:00
source: agentmemory
session_id: 20260822_095657_6e74af
importance: 4
confidence: 1
---
# Summary

A patch replaced the collapsed 'am' command definition in the Hermes config with a properly structured YAML mapping. The new definition adds args_hint and description metadata while keeping the same command execution. The edit succeeded with clean lint, though a warning notes the file was previously read partially.

## Facts
- Tool: patch with mode replace
- Path: /Users/davec/.hermes/config.yaml
- Old string collapsed 'am' into a single quoted YAML scalar containing command and type
- New string expands 'am' into a YAML mapping with command, args_hint, description, and type fields
- Patch succeeded; diff applied at lines 666-678
- Lint status: ok
- Warning: config.yaml was last read with offset/limit pagination (partial view); full re-read advised before overwriting

## Concepts
- YAML configuration editing
- patch tool
- Hermes agent config

## Files
- `/Users/davec/.hermes/config.yaml`

_Importance: 4 · Confidence: 1_
