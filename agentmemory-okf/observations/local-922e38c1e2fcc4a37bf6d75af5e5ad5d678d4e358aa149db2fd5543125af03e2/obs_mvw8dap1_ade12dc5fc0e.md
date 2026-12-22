---
type: CommandRun
title: Inspected Hermes config for context engine and plugins
description: Checked ~/.hermes/config.yaml and ~/.hermes/plugins/ layout on /Users/davec
resource: agentmemory://observation/obs_mvw8dap1_ade12dc5fc0e
tags: ["Hermes agent configuration", "context engine", "plugins directory", "fast-jev", "commandrun"]
timestamp: 2026-10-31T10:00:37.474388+00:00
source: agentmemory
session_id: local-922e38c1e2fcc4a37bf6d75af5e5ad5d678d4e358aa149db2fd5543125af03e2
importance: 2
confidence: 1
---
# Summary

The command was run to determine which context engine is active and which plugins are available in the Hermes setup. It confirmed that the active context engine is fast-jev and that a plugin of the same name exists, while a plugins/context_engine/ directory is absent, so engine configuration is handled at the top level rather than in a dedicated plugin folder.

## Facts
- In ~/.hermes/config.yaml around line 1248, the config has a "context:" section with "engine: fast-jev".
- ~/.hermes/plugins/ contains: agentmemory_observer (directory), agentmemory_observer.py (file), fast-jev, homeassistant, image_gen, memory-wiki, web-search-plus.
- ~/.hermes/plugins/context_engine/ does not exist; the final ls produced no output and the command exited with code 1.

## Concepts
- Hermes agent configuration
- context engine
- plugins directory
- fast-jev

## Files
- `/Users/davec/.hermes/config.yaml`
- `/Users/davec/.hermes/plugins/`

_Importance: 2 · Confidence: 1_
