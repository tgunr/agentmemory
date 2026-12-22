---
type: CommandRun
title: YAML project list parsing fails with TypeError
description: Reading ~/.hermes/profiles/cc/projects.yaml via PyYAML
resource: agentmemory://observation/obs_mtd80oh3_7d91f3cdec4f
tags: ["YAML parsing", "Python TypeError", "configuration file structure", "commandrun"]
timestamp: 2026-08-28T17:23:46.788932+00:00
source: agentmemory
session_id: 20260828_122050_a979c1
importance: 3
confidence: 1
---
# Summary

A Python one-liner attempted to load and iterate project entries from a YAML profile file, expecting each item to be a dictionary with a 'name' key. The YAML loaded successfully but iteration failed because the parsed items are strings, revealing a mismatch between the code's assumed schema and the actual file structure.

## Facts
- Command used python3 with yaml.safe_load to read ~/.hermes/profiles/cc/projects.yaml
- Error: TypeError: string indices must be integers, not 'str' at line 6 accessing x['name']
- The variable x is a string rather than a dict, indicating the YAML top-level structure is a list of strings or has an unexpected schema
- Exit code was 1; no output printed before the exception

## Concepts
- YAML parsing
- Python TypeError
- configuration file structure

## Files
- `~/.hermes/profiles/cc/projects.yaml`

_Importance: 3 · Confidence: 1_
