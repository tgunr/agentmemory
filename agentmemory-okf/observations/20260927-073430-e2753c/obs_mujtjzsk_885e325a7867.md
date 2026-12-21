---
type: Error
title: Schema probe failed: KeyError 'Model' in /tmp/kilo-schema2.json
description: Ad-hoc Python refused to print Model $def and Config.model property
resource: agentmemory://observation/obs_mujtjzsk_885e325a7867
tags: ["JSON Schema $defs inspection", "python json KeyError debugging", "schema definition naming", "heredoc python script", "error"]
timestamp: 2026-09-27T12:52:59.251348+00:00
source: agentmemory
session_id: 20260927_073430_e2753c
importance: 3
confidence: 1
---
# Summary

An inspection script tried to dump the 'Model' definition and the Config.model property from the cached schema at /tmp/kilo-schema2.json, but the top-level $defs dict has no 'Model' key. The schema's definition naming must be checked (e.g., list d.keys()) before probing specific entries; also note the hook reported exit_code 0 alongside a traceback.

## Facts
- Ran inline python3 heredoc loading /tmp/kilo-schema2.json and inspecting s['$defs']
- Failed at line 4 with KeyError: 'Model' — no $defs entry named 'Model'
- Planned second print of d['Config']['properties']['model'] never executed
- Reported exit_code 0 despite Python traceback, so exit code alone is unreliable for detecting this failure

## Concepts
- JSON Schema $defs inspection
- python json KeyError debugging
- schema definition naming
- heredoc python script

## Files
- `/tmp/kilo-schema2.json`

_Importance: 3 · Confidence: 1_
