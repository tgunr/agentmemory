---
type: CommandRun
title: Compared Hermes config backups to current MCP lazy flags
description: Diffed saved config backups against current Hermes YAML files
resource: agentmemory://observation/obs_mxmabfht_d0d92d8178ac
tags: ["YAML configuration", "MCP lazy loading", "config diff", "Hermes profiles", "commandrun"]
timestamp: 2026-12-13T20:16:52.529608+00:00
source: agentmemory
session_id: local-3b6be42298d0bc4bc12206b293fef43f92a43a66ef16eb8a081974e3b9b6b3c5
importance: 5
confidence: 1
---
# Summary

The command compared saved config backups with current Hermes YAML files. Current files contain multiple newly added `lazy: true` entries, while backups retain Discord configuration and toolset blocks that are absent or changed in current files. Output was truncated before the systems and worker profiles.

## Facts
- Ran diffs between /tmp backup configs and current ~/.hermes configs for config.yaml plus six profiles.
- Main config.yaml diff has 132 lines; current adds eight `lazy: true` entries while backup contains removed Discord settings and toolset entries.
- profiles/ai/config.yaml diff has 18 lines and adds two `lazy: true` entries.
- profiles/cc/config.yaml diff has 184 lines; adds thirteen `lazy: true` entries and backup retains removed Discord settings.
- profiles/designer/config.yaml diff has 119 lines; adds fourteen `lazy: true` entries and backup retains removed Discord/hermes-discord toolset entries.
- profiles/ollama output follows the same removed-Discord/added-lazy pattern before truncation.
- Command output was truncated before systems and worker profile results.

## Concepts
- YAML configuration
- MCP lazy loading
- config diff
- Hermes profiles

## Files
- `~/.hermes/config.yaml`
- `~/.hermes/profiles/ai/config.yaml`
- `~/.hermes/profiles/cc/config.yaml`
- `~/.hermes/profiles/designer/config.yaml`
- `~/.hermes/profiles/ollama/config.yaml`
- `~/.hermes/profiles/systems/config.yaml`
- `~/.hermes/profiles/worker/config.yaml`
- `/tmp/config.yaml.bak-mcp`

_Importance: 5 · Confidence: 1_
