---
type: FileRead
title: Read projects.py script
description: Inspecting the Hermes project registry manager
resource: agentmemory://observation/obs_mwuoxvio_80951279f393
tags: ["project registry", "YAML configuration", "hierarchical data structures", "profile resolution", "CLI tool", "fileread"]
timestamp: 2026-11-24T12:48:41.424005+00:00
source: agentmemory
session_id: local-6553cd15b597e25d370561c35ed697087138345c4500b60b1cbc5906b34b6563
importance: 5
confidence: 1
---
# Summary

The user read the contents of `projects.py` to understand how the Hermes project registry manager works. The script handles project metadata, hierarchy, and filesystem synchronization via YAML configuration files.

## Facts
- The script manages a project registry using YAML files.
- Profile resolution order: $HERMES_PROJECT_FILE > $HERMES_PROFILE + $HERMES_HOME > ~/.hermes/projects.yaml.
- Supports hierarchical project structures using a 'parent' property.
- Commands include list, tree, show, create, update, move, delete, archive, restore, note, use, switch, detect, stats, export, and session linking.
- Requires the `pyyaml` package.

## Concepts
- project registry
- YAML configuration
- hierarchical data structures
- profile resolution
- CLI tool

## Files
- `/Users/davec/.hermes/skills/productivity/projects/scripts/projects.py`

_Importance: 5 · Confidence: 1_
