---
type: CommandRun
title: Checked for agentmemory plugin config file
description: Terminal search for ~/.hermes/plugins/agentmemory.yaml and profile variant
resource: agentmemory://observation/obs_mt4dp1fr_18235bedaaec
tags: ["agentmemory plugin", "Hermes configuration layout", "YAML plugin config", "commandrun"]
timestamp: 2026-08-22T12:52:45.828018+00:00
source: agentmemory
session_id: 20260822_074946_306990
importance: 2
confidence: 1
---
# Summary

A terminal command was run to locate an agentmemory plugin configuration file under the Hermes home directories. Both the standard plugins path and the default profile plugins path were probed, but no file was found, indicating agentmemory is not configured or not installed in either location.

## Facts
- Command attempted to cat ~/.hermes/plugins/agentmemory.yaml first
- Fallback path ~/.hermes/profiles/default/plugins/agentmemory.yaml was also checked
- Neither file exists; output was "no agentmemory plugin file found"
- Command exited with code 0 because the fallback echo succeeded

## Concepts
- agentmemory plugin
- Hermes configuration layout
- YAML plugin config

## Files
- `~/.hermes/plugins/agentmemory.yaml`
- `~/.hermes/profiles/default/plugins/agentmemory.yaml`

_Importance: 2 · Confidence: 1_
