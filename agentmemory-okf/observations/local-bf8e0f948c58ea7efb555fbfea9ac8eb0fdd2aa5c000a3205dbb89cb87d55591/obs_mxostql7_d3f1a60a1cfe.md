---
type: CommandRun
title: Inspect WarpOss completions and settings schema
description: Running binary commands to extract CLI metadata
resource: agentmemory://observation/obs_mxostql7_d3f1a60a1cfe
tags: ["zsh completions", "settings schema", "CLI introspection", "JSON schema", "commandrun"]
timestamp: 2026-12-15T14:30:32.155779+00:00
source: agentmemory
session_id: local-bf8e0f948c58ea7efb555fbfea9ac8eb0fdd2aa5c000a3205dbb89cb87d55591
importance: 4
confidence: 1
---
# Summary

The agent executed a shell command to retrieve Zsh completion definitions and a partial dump of the application's settings schema. This provides insight into the CLI structure and the configuration parameters available for warp-oss.

## Facts
- Command executed: B=./target/debug/bundle/osx/WarpOss.app/Contents/MacOS/warp-oss; $B completions zsh and $B dump-settings-schema
- Zsh completions header identified: #compdef warp-oss
- Settings schema contains AccessibilityVerbosity definition with verbosity levels (e.g., 'verbose')
- The command returned exit code 0

## Concepts
- zsh completions
- settings schema
- CLI introspection
- JSON schema

## Files
- `~/Work/OpenWarp/target/debug/bundle/osx/WarpOss.app/Contents/MacOS/warp-oss`

_Importance: 4 · Confidence: 1_
