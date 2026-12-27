---
type: CommandRun
title: Inspect Hermes config.yaml structure via Python
description: Terminal command in ~/.hermes parsing config.yaml with yaml.safe_load
resource: agentmemory://observation/obs_mxuay3vu_b820bd442683
tags: ["YAML configuration parsing", "Hermes config schema", "platform enablement flags", "commandrun"]
timestamp: 2026-12-19T10:56:39.978921+00:00
source: agentmemory
session_id: local-28c6b1b8986589d37fe7b6ed9f15b37253a6686b4d97fa862c3d33682612933d
importance: 3
confidence: 1
---
# Summary

A Python one-liner was executed in ~/.hermes to inspect config.yaml, revealing the top-level configuration schema, gateway settings, and platform states. The output confirms telegram and discord platforms exist but are both disabled with no extra keys. This was a read-only inspection providing visibility into the Hermes configuration structure without modifying any files.

## Facts
- Command executed Python script in ~/.hermes to load and print config.yaml structure
- Top-level config keys include agent, gateway, platforms, plugins, model, tools, webapp, x_search, and 59 total keys
- Gateway keys: media_delivery_allow_dirs, message_timestamps, multiplex_profiles, service_install_choice, strict, trust_recent_files, trust_recent_files_seconds
- telegram platform: enabled=False, extra keys=[]
- discord platform: enabled=False, extra keys=[]
- Exit code 0, duration 421ms, no errors

## Concepts
- YAML configuration parsing
- Hermes config schema
- platform enablement flags

## Files
- `~/.hermes/config.yaml`

_Importance: 3 · Confidence: 1_
