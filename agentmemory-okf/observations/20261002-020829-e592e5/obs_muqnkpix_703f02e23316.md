---
type: CommandRun
title: Inspected Hermes profile providers and SQLite project registry
description: Terminal check in ~/.hermes comparing default, cc, and ollama configs and projects.db rows
resource: agentmemory://observation/obs_muqnkpix_703f02e23316
tags: ["Hermes profile configuration", "Python YAML parsing", "SQLite projects table", "project registry", "commandrun"]
timestamp: 2026-10-02T07:39:58.135190+00:00
source: agentmemory
session_id: 20261002_020829_e592e5
importance: 3
confidence: 1
---
# Summary

A terminal diagnostic tried to inspect Hermes provider configuration and SQLite project registries for default and cc profiles. The PyYAML import blocked provider-key output, while the cc projects.db query returned rows; default returned none. The result is incomplete and needs a rerun without head or pipes to verify schemas, row counts, and real exit status.

## Facts
- Provider inspection failed before printing any provider keys because Python lacked PyYAML: ModuleNotFoundError: No module named 'yaml'.
- The command attempted to read profiles/default/config.yaml, profiles/cc/config.yaml, and profiles/ollama/config.yaml, but the import error prevented loading them.
- SQLite query for profiles/default/projects.db returned no project rows.
- SQLite query for profiles/cc/projects.db displayed 20 project rows due to head -20, with columns id, slug, name, primary_path, archived.
- Examples include p_2291448e|amsler-grid|Amsler Grid|/Volumes/projects/uv/Amsler Grid|0 and p_1888cd08|uv|UV|/Volumes/projects/uv|0.
- Some cc projects have empty primary_path, such as p_013b6e45 aspire and p_1044466c lettering, and others point outside /Volumes/projects/uv to CNC, 3D, or Epoxy paths.
- Tool warning: exit_code 0 reflects the last pipeline command, head, not the original command; output contains failure indicators, so rerun without pipes to confirm the real exit status.

## Concepts
- Hermes profile configuration
- Python YAML parsing
- SQLite projects table
- project registry

## Files
- `~/.hermes/profiles/default/config.yaml`
- `~/.hermes/profiles/cc/config.yaml`
- `~/.hermes/profiles/ollama/config.yaml`
- `~/.hermes/profiles/default/projects.db`
- `~/.hermes/profiles/cc/projects.db`

_Importance: 3 · Confidence: 1_
