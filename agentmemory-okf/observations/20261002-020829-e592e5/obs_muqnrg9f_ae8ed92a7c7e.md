---
type: CommandRun
title: Verified hermes projects.yaml and yaml module availability
description: Post-tool terminal inspection of ~/.hermes config and Python environments
resource: agentmemory://observation/obs_muqnrg9f_ae8ed92a7c7e
tags: ["PyYAML", "Python virtual environment", "YAML configuration", "commandrun"]
timestamp: 2026-10-02T07:45:12.720650+00:00
source: agentmemory
session_id: 20261002_020829_e592e5
importance: 5
confidence: 1
---
# Summary

Ran a terminal command to inspect the hermes configuration files and check which Python interpreters have the yaml module available. Found that the default profile projects.yaml exists with content, while the root projects.yaml is effectively empty, and only the hermes-agent virtualenv provides PyYAML 6.0.3.

## Facts
- profiles/default/projects.yaml exists at ~/.hermes/profiles/default/projects.yaml, 4997 bytes, mode -rw-------, owner davec:staff, dated Aug 23 06:02
- Root ~/.hermes/projects.yaml contains empty lists: projects: [] and project_order: []
- yaml Python module (PyYAML 6.0.3) is only available in ~/.hermes/hermes-agent/.venv/bin/python3
- System python3 and /opt/homebrew/bin/python3 do not have the yaml module installed

## Concepts
- PyYAML
- Python virtual environment
- YAML configuration

## Files
- `~/.hermes/profiles/default/projects.yaml`
- `~/.hermes/projects.yaml`
- `~/.hermes/hermes-agent/.venv/bin/python3`

_Importance: 5 · Confidence: 1_
