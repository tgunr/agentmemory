---
type: Error
title: ModuleNotFoundError: missing ruamel module during import chain
description: hermes-verify-move.py fails at hermes_yaml.py
resource: agentmemory://observation/obs_mvxvbl99_cef23acdfd18
tags: ["Python module import chain", "Missing dependency ruamel.yaml", "hermes_yaml", "error"]
timestamp: 2026-11-01T13:30:55.191928+00:00
source: agentmemory
session_id: local-c798b807ec45a329e5ddb492ad026a476129607487a7ecffa7d8b7c930295a82
importance: 5
confidence: 1
---
# Summary

A pre-move verification script failed to import hermes_state_registry because a third-party dependency is missing. The import chain passes through multiple Hermes agent modules before reaching hermes_yaml.py, which attempts to import ruamel.yaml.YAML but the ruamel package is not installed in the target Python 3.14 environment, halting verification.

## Facts
- Command ran from ~/.hermes/hermes-agent using python-3.14.9+20261021-darwin-arm64
- Script /tmp/hermes-verify-move.py failed with ModuleNotFoundError: No module named 'ruamel'
- Failure occurs at /Users/davec/.hermes/hermes-agent/hermes_yaml.py line 10: from ruamel.yaml import YAML
- Import chain: hermes_state_registry → hermes_state_common → agent.context_compressor → agent.auxiliary_client → agent.credential_pool → hermes_cli.config → hermes_yaml
- Command output was filtered with grep -v "walresetbug"; exit_code reported as 0

## Concepts
- Python module import chain
- Missing dependency ruamel.yaml
- hermes_yaml

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_yaml.py`
- `/tmp/hermes-verify-move.py`

_Importance: 5 · Confidence: 1_
