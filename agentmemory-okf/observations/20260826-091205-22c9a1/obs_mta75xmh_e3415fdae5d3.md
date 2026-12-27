---
type: file_edit
title: Fix restore_cloud_model YAML file handling
description: Updated tq_switch.sh to open config.yaml explicitly for ruamel YAML
resource: agentmemory://observation/obs_mta75xmh_e3415fdae5d3
tags: ["ruamel.yaml", "YAML configuration editing", "file handle usage", "file_edit"]
timestamp: 2026-08-26T14:36:33.783225+00:00
source: agentmemory
session_id: 20260826_091205_22c9a1
importance: 4
confidence: 1
---
# Summary

The restore_cloud_model function was corrected to pass file objects rather than a filesystem path to ruamel.yaml's load and dump methods. This ensures the Hermes cloud model configuration is read and written correctly.

## Facts
- Modified /Users/davec/MCP_Local/turboquant-mlx-work/tq_switch.sh
- Changed `y.load(p)` to `with open(p) as f: d = y.load(f) or CommentedMap()`
- Changed `y.dump(d, p)` to `with open(p, "w") as f: y.dump(d, f)`
- Target config remains /Users/davec/.hermes/profiles/default/config.yaml
- Model restored to kilocode/tencent/hy3:free with provider kilocode, empty base_url, context_length 128000

## Concepts
- ruamel.yaml
- YAML configuration editing
- file handle usage

## Files
- `/Users/davec/MCP_Local/turboquant-mlx-work/tq_switch.sh`

_Importance: 4 · Confidence: 1_
