---
type: CommandRun
title: System Environment Audit
description: Checking session logs, MCP server configurations, and skill definitions
resource: agentmemory://observation/obs_muqkw2xg_d7f7c35e16e9
tags: ["MCP servers", "Python dependency management", "system audit", "PyYAML", "commandrun"]
timestamp: 2026-10-02T06:24:49.874150+00:00
source: agentmemory
session_id: 20261002_012002_5c93fd
importance: 3
confidence: 1
---
# Summary

The command attempted to audit the Hermes system state, including session history, MCP server status, and available skills. While session and skill counts were retrieved, the MCP server inspection failed due to a missing Python dependency (PyYAML).

## Facts
- 312 request dump JSON files exist in ~/.hermes/sessions/
- 198 SKILL.md files found in ~/.hermes/skills
- Python environment lacks the 'yaml' module, preventing MCP configuration inspection

## Concepts
- MCP servers
- Python dependency management
- system audit
- PyYAML

## Files
- `~/.hermes/sessions/request_dump_*.json`
- `~/.hermes/config.yaml`
- `~/.hermes/skills/SKILL.md`

_Importance: 3 · Confidence: 1_
