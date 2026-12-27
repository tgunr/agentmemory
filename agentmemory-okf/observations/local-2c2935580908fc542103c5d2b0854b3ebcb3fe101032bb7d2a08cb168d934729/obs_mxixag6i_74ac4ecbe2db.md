---
type: CommandRun
title: Dump desktop slash registry JSON
description: Ran dump_desktop_slash_registry.py in ~/.hermes/hermes-agent
resource: agentmemory://observation/obs_mxixag6i_74ac4ecbe2db
tags: ["desktop slash registry", "JSON validation", "Python script execution", "slash command mapping", "commandrun"]
timestamp: 2026-12-11T11:48:53.226039+00:00
source: agentmemory
session_id: local-2c2935580908fc542103c5d2b0854b3ebcb3fe101032bb7d2a08cb168d934729
importance: 5
confidence: 1
---
# Summary

A post-tool terminal command regenerated the desktop slash registry by running a Python dump script in the hermes-agent directory. The output JSON file was written and validated as valid JSON with no merge conflict markers. Slash command mappings include /proj and /projects as null, and /prompt mapped to terminal.

## Facts
- Command executed: scripts/hermes-python scripts/dump_desktop_slash_registry.py with 300s timeout
- Wrote apps/desktop/src/lib/desktop-slash-registry.json successfully
- JSON validation passed; grep for merge markers returned 0
- Registry entries found: /proj: null, /projects: null, /prompt: terminal
- Exit code 0, duration 26450ms; command auto-approved after script-execution flag

## Concepts
- desktop slash registry
- JSON validation
- Python script execution
- slash command mapping

## Files
- `apps/desktop/src/lib/desktop-slash-registry.json`
- `scripts/dump_desktop_slash_registry.py`

_Importance: 5 · Confidence: 1_
