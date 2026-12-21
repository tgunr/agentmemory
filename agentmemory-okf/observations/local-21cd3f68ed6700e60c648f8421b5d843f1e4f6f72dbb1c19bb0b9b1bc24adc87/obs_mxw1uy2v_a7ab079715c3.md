---
type: FileRead
title: Read opportunity scanner config.py schema and defaults
description: /home/davec/.hermes/kanban/workspaces/t_a432cdc0/opportunity_scanner/config.py
resource: agentmemory://observation/obs_mxw1uy2v_a7ab079715c3
tags: ["configuration validation", "opportunity scanner config", "YAML/JSON schema", "dataclasses", "fileread"]
timestamp: 2026-12-20T16:17:48.295875+00:00
source: agentmemory
session_id: local-21cd3f68ed6700e60c648f8421b5d843f1e4f6f72dbb1c19bb0b9b1bc24adc87
importance: 5
confidence: 1
---
# Summary

Read the configuration module for the daily opportunity scanner. It defines YAML/JSON schema, defaults, regex ID patterns, and upfront validation that reports all config problems at once with location hints. The scanner targets manufacturing/trade opportunities and forbids inline secrets, using auth_env env var references instead.

## Facts
- File path: /home/davec/.hermes/kanban/workspaces/t_a432cdc0/opportunity_scanner/config.py
- Defines CORE_TOPICS: laser-cutting, cnc, sign-making, cabinetry, automation
- SOURCE_TYPES: reddit, web; TOPIC_KEYS: id, label, keywords, skills, weight, notes
- DEFAULTS include version 1, timezone America/Chicago, run_hour 7, output_dir ./out, max_items_per_source 25
- Uses ConfigError (ValueError subclass) that collects all validation problems together with location prefixes and hints
- No secrets allowed in file; credentials referenced via auth_env environment variable names only
- Exports: CORE_TOPICS, DEFAULTS, ConfigError, ScannerConfig, SourceConfig, TopicConfig, load_config, main, validate

## Concepts
- configuration validation
- opportunity scanner config
- YAML/JSON schema
- dataclasses

## Files
- `/home/davec/.hermes/kanban/workspaces/t_a432cdc0/opportunity_scanner/config.py`

_Importance: 5 · Confidence: 1_
