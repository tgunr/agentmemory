---
type: Search
title: api_server configuration search in hermes-cli
description: Searched hermes_cli/config.py and cli-config.yaml.example for api_server references
resource: agentmemory://observation/obs_mxvukxk6_4fb2520b5994
tags: ["api_server configuration", "YAML config", "search"]
timestamp: 2026-12-20T12:54:03.747213+00:00
source: agentmemory
session_id: local-37d5aff47d19ec008369397d3dff8f43141ca070fd72afddd6e244789bc8676e
importance: 3
confidence: 1
---
# Summary

Searched for api_server configuration references in the Hermes agent CLI project. No results were found in hermes_cli/config.py, but an example config file contains a commented-out api_server block with authentication key and model routes settings, suggesting api_server integration is configurable but not yet enabled.

## Facts
- No matches for "api_server" found in hermes_cli/config.py
- cli-config.yaml.example lines 1175-1179 contain a commented-out api_server configuration block
- api_server block includes enabled: true, extra.key: "your-api-server-secret", and model_routes fields
- Command exit code was 0

## Concepts
- api_server configuration
- YAML config

## Files
- `hermes_cli/config.py`
- `cli-config.yaml.example`

_Importance: 3 · Confidence: 1_
