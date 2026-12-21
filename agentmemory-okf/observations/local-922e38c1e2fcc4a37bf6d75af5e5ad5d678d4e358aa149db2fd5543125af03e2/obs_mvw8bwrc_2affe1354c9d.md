---
type: Error
title: Python inline script failed: hermes-agent wrapper treated '-' as a file path
description: Ran from /Users/davec/.hermes/hermes-agent with HERMES_HOME=~/.hermes
resource: agentmemory://observation/obs_mvw8bwrc_2affe1354c9d
tags: ["Hermes CLI configuration", "model context length resolution", "compatible custom providers", "Python inline execution interception", "error"]
timestamp: 2026-10-31T09:59:32.757518+00:00
source: agentmemory
session_id: local-922e38c1e2fcc4a37bf6d75af5e5ad5d678d4e358aa149db2fd5543125af03e2
importance: 3
confidence: 1
---
# Summary

A diagnostic Python snippet meant to print Hermes model configuration and resolved context length failed before executing because the hermes-agent environment rewrote the inline script into a file-path execution targeting '-', which does not exist. No configuration was inspected.

## Facts
- Command attempted to inspect Hermes CLI config: load_cli_config, model config (excluding keys), compatible custom providers, and resolve_display_context_length
- The inline Python was intercepted/wrapped and executed via runpy.run_path('/Users/davec/.hermes/hermes-agent/-')
- Error: FileNotFoundError [Errno 2] No such file or directory: '/Users/davec/.hermes/hermes-agent/-'
- Exit code: 1; no partial config output was produced
- Intended modules: cli.py (load_cli_config), hermes_cli/model_switch.py (resolve_display_context_length), hermes_cli/config.py (get_compatible_custom_providers)

## Concepts
- Hermes CLI configuration
- model context length resolution
- compatible custom providers
- Python inline execution interception

## Files
- `/Users/davec/.hermes/hermes-agent/cli.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/model_switch.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/config.py`

_Importance: 3 · Confidence: 1_
