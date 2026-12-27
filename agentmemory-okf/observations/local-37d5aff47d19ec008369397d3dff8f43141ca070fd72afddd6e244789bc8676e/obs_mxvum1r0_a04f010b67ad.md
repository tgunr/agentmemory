---
type: CommandRun
title: Grep search for API server configuration keys
description: Searched hermes_cli/config.py and ~/.hermes/config.yaml for API_SERVER_ENABLED/API_SERVER_KEY/api_server
resource: agentmemory://observation/obs_mxvum1r0_a04f010b67ad
tags: ["configuration search", "API server keys", "secret management", "hermes_cli", "commandrun"]
timestamp: 2026-12-20T12:54:55.835045+00:00
source: agentmemory
session_id: local-37d5aff47d19ec008369397d3dff8f43141ca070fd72afddd6e244789bc8676e
importance: 4
confidence: 1
---
# Summary

A terminal grep was executed to locate references to API_SERVER_ENABLED and API_SERVER_KEY in the Hermes CLI config and any api_server settings in the user config file. The only match was API_SERVER_KEY appearing in hermes_cli/config.py line 843 among a list of secret configuration keys; neither API_SERVER_ENABLED nor any api_server configuration exists in ~/.hermes/config.yaml.

## Facts
- API_SERVER_KEY found at hermes_cli/config.py line 843, listed alongside TOOL_GATEWAY_USER_TOKEN, TAVILY_API_KEY, PERPLEXITY_API_KEY
- API_SERVER_ENABLED was not found in hermes_cli/config.py
- No matches for "api_server" were found in ~/.hermes/config.yaml
- Command exit code was 0 with no errors

## Concepts
- configuration search
- API server keys
- secret management
- hermes_cli

## Files
- `~/.hermes/hermes-agent/hermes_cli/config.py`
- `~/.hermes/config.yaml`

_Importance: 4 · Confidence: 1_
