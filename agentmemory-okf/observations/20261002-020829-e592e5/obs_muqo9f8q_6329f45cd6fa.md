---
type: file_edit
title: Added kilocode provider config to Hermes config.yaml
description: Patch applied to /Users/davec/.hermes/profiles/default/config.yaml
resource: agentmemory://observation/obs_muqo9f8q_6329f45cd6fa
tags: ["YAML configuration", "AI provider configuration", "Hermes config", "kilocode", "file_edit"]
timestamp: 2026-10-02T07:59:11.208717+00:00
source: agentmemory
session_id: 20261002_020829_e592e5
importance: 5
confidence: 1
---
# Summary

A patch tool call inserted a new kilocode provider configuration block into the Hermes config.yaml under the existing context_length/discover_models section. The block defines the Kilo Code API gateway URL, an API key pulled from environment variable KILOCODE_API_KEY, a default model, and three model entries with varying context lengths. The operation succeeded and passed linting.

## Facts
- Path: /Users/davec/.hermes/profiles/default/config.yaml
- Added kilocode block with api: https://api.kilo.ai/api/gateway
- API key referenced as ${KILOCODE_API_KEY}
- Default model: kilo-auto/free
- Three models defined: kilo-auto/free (256000 ctx), kilo-auto/efficient (1000000 ctx), kilo-auto/balanced (1000000 ctx)
- discover_models set to false in kilocode section
- _config_version remains 46
- Patch succeeded with lint status ok

## Concepts
- YAML configuration
- AI provider configuration
- Hermes config
- kilocode

## Files
- `/Users/davec/.hermes/profiles/default/config.yaml`

_Importance: 5 · Confidence: 1_
