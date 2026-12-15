---
type: CommandRun
title: Inspect plugin configurations in Hermes profiles
description: Checking agentmemory_observer status across designer and cc profiles
resource: agentmemory://observation/obs_muuruist_08ba5cef1a86
tags: ["plugin configuration", "YAML configuration", "Hermes profiles", "PyYAML", "commandrun"]
timestamp: 2026-10-05T04:50:39.145755+00:00
source: agentmemory
session_id: 20261004_233515_2ac5e9
importance: 4
confidence: 1
---
# Summary

The agent attempted to verify the configuration of the agentmemory_observer plugin across different Hermes profiles. While grep confirmed the plugin is enabled in both designer and cc profiles, the automated python check failed because the yaml module was not available in the current environment.

## Facts
- In designer/config.yaml, agentmemory_observer is enabled (line 780).
- In cc/config.yaml, agentmemory_observer is enabled (line 722).
- Python script failed to run due to missing 'yaml' module (PyYAML).

## Concepts
- plugin configuration
- YAML configuration
- Hermes profiles
- PyYAML

## Files
- `~/.hermes/profiles/designer/config.yaml`
- `~/.hermes/profiles/cc/config.yaml`

_Importance: 4 · Confidence: 1_
