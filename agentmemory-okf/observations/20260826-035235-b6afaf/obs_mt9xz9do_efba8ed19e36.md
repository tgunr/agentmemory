---
type: CommandRun
title: Grep finds discover_models config in hermes_cli config.py
description: Searched hermes_cli/config.py for model discovery and provider model references
resource: agentmemory://observation/obs_mt9xz9do_efba8ed19e36
tags: ["model discovery", "CLI configuration", "hermes_agent", "commandrun"]
timestamp: 2026-08-26T10:19:25.880921+00:00
source: agentmemory
session_id: 20260826_035235_b6afaf
importance: 5
confidence: 1
---
# Summary

A terminal grep searched hermes_cli/config.py for model discovery related keys. Only discover_models was found, appearing in a field list at line 1394, being read as a boolean from config at lines 1532-1534, and referenced at line 1583. This indicates the Hermes CLI supports a discover_models configuration option for model discovery functionality.

## Facts
- Command searched /Users/davec/.hermes/hermes-agent/hermes_cli/config.py for list_provider_models, provider_models, discover_models, turboquant, /v1/models
- Only "discover_models" matched, appearing at lines 1394, 1532-1534, and 1583
- Line 1394 lists discover_models in a configuration field list alongside extra_body and extra_headers
- Lines 1532-1534 read discover_models as a boolean from config entry and normalize it

## Concepts
- model discovery
- CLI configuration
- hermes_agent

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/config.py`

_Importance: 5 · Confidence: 1_
