---
type: Search
title: Search editable finder for MAPPING/NAMESPACES/yaml
description: In __editable___hermes_agent_0_20_0_finder.py
resource: agentmemory://observation/obs_muuumt2r_a3cc2c29a77d
tags: ["editable install", "import finder", "package mapping", "namespace packages", "search"]
timestamp: 2026-10-05T06:08:38.066409+00:00
source: agentmemory
session_id: 20261004_225025_0a04a6
importance: 2
confidence: 1
---
# Summary

A search of the editable-install finder for hermes-agent 0.20.0 located the MAPPING and NAMESPACES dictionaries that route import names to source tree paths under /Users/davec/.hermes/hermes-agent. The 'yaml' portion of the pattern produced no visible matches in the truncated output, suggesting yaml handling lives elsewhere.

## Facts
- File searched: /Users/davec/.venv/lib/python3.13/site-packages/__editable___hermes_agent_0_20_0_finder.py
- MAPPING dict maps top-level packages/modules to /Users/davec/.hermes/hermes-agent/ paths (acp_adapter, agent, batch_runner, cli, cron, gateway, hermes_bootstrap, hermes_cli, etc.)
- NAMESPACES dict maps namespace packages like tools.wakewords, tools.neutts_samples, hermes_cli.web_dist and subdirs to source paths
- PATH_PLACEHOLDER defined as '__editable__.hermes_agent-0.20.0.finder.__path_hook__'
- Finder class has find_spec classmethod handling top-level packages/modules via MAPPING
- Search pattern 'yaml' did not appear in shown matches; only MAPPING and NAMESPACES matched
- Results truncated at 12 lines (total_count 47, lower bound)

## Concepts
- editable install
- import finder
- package mapping
- namespace packages

## Files
- `/Users/davec/.venv/lib/python3.13/site-packages/__editable___hermes_agent_0_20_0_finder.py`

_Importance: 2 · Confidence: 1_
