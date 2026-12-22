---
type: file_write
title: Create read-only Hermes quick-command probe script
description: Python script written to /tmp/hermes-verify-quickcmd.py to inspect ~/.hermes/config.yaml without exposing secrets
resource: agentmemory://observation/obs_mura0ikp_5162b4f7d5d2
tags: ["Hermes config quick_commands", "read-only config probe", "regex parsing of YAML text", "virtualenv python3 path", "secret-safe output", "file_write"]
timestamp: 2026-10-02T18:08:07.175048+00:00
source: agentmemory
session_id: 20261002_015329_60e768
importance: 3
confidence: 1
---
# Summary

A Python diagnostic probe was created to inspect the Hermes config's quick_commands section safely without printing the entire file. It extracts the optimize entry and aggregates how many commands still invoke bare python3 versus the virtualenv interpreter. This supports verifying configuration changes while keeping secrets out of output.

## Facts
- Script is 1378 bytes and was written with verified=true and lint status ok.
- The script reads ~/.hermes/config.yaml using os.path.expanduser and processes raw text, avoiding a full YAML parse.
- It regex-extracts the optimize quick-command entry and prints it verbatim.
- It counts total command entries, entries starting with bare python3, and entries using /venv/bin/python3.
- It samples only script basenames from bare python3 entries, limiting exposure to args or secret values.
- Resolved output path was /private/tmp/hermes-verify-quickcmd.py.

## Concepts
- Hermes config quick_commands
- read-only config probe
- regex parsing of YAML text
- virtualenv python3 path
- secret-safe output

## Files
- `/tmp/hermes-verify-quickcmd.py`
- `/private/tmp/hermes-verify-quickcmd.py`

_Importance: 3 · Confidence: 1_
