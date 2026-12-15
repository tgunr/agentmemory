---
type: FileRead
title: Read Hermes configuration profile
description: Inspecting quick_commands in config.yaml
resource: agentmemory://observation/obs_mtd8e8wt_dd12d956d607
tags: ["CLI command aliases", "configuration management", "python script automation", "quick_commands", "fileread"]
timestamp: 2026-08-28T17:34:19.803346+00:00
source: agentmemory
session_id: 20260828_122050_a979c1
importance: 3
confidence: 1
---
# Summary

The user read a segment of the Hermes profile configuration to understand the available quick command shortcuts. This mapping reveals the underlying directory structure for various skills like model-selection-routing, classify, and hermes-workspace-context.

## Facts
- File path: /Users/davec/.hermes/profiles/cc/config.yaml
- The configuration defines various 'quick_commands' mapping aliases to python scripts.
- Commands include 'route', 'classify', 'optimize', 'session-transfer', 'session-merge', 'session-move', 'project-list', 'project-stats', 'project-detect', 'action', and 'am'.
- Most commands execute python3 scripts located within ~/.hermes/skills/ directories.

## Concepts
- CLI command aliases
- configuration management
- python script automation
- quick_commands

## Files
- `/Users/davec/.hermes/profiles/cc/config.yaml`

_Importance: 3 · Confidence: 1_
