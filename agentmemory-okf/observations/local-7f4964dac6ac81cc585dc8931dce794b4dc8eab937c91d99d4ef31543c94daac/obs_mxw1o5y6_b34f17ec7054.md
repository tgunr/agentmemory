---
type: FileRead
title: Configuration schema module for opportunity scanner
description: Python module defining config dataclasses, defaults, and validation
resource: agentmemory://observation/obs_mxw1o5y6_b34f17ec7054
tags: ["configuration schema validation", "Python dataclasses", "opportunity scanner config", "fileread"]
timestamp: 2026-12-20T16:12:31.902278+00:00
source: agentmemory
session_id: local-7f4964dac6ac81cc585dc8931dce794b4dc8eab937c91d99d4ef31543c94daac
importance: 3
confidence: 1
---
# Summary

Read a Python configuration module that defines the schema, defaults, and validation logic for a daily opportunity scanner. It includes dataclasses for ScannerConfig, SourceConfig, and TopicConfig, plus a ConfigError class that reports all validation issues at once with document locations. The module enforces no secrets in the config file and supports Reddit and web source types.

## Facts
- Module defines CORE_TOPICS: laser-cutting, cnc, sign-making, cabinetry, automation
- SOURCE_TYPES are reddit and web
- DEFAULTS dict includes version 1, timezone America/Chicago, run_hour 7, output_dir ./out, max_items_per_source 25, rate_limit_delay_seconds 2.0, dedupe_window_days 30
- ConfigError class aggregates all validation problems with document paths and hints
- Dataclasses defined: ScannerConfig, SourceConfig, TopicConfig
- Config file supports YAML or JSON with global settings, sources list, and topics list
- Secrets must not be in config file; credentials referenced via auth_env environment variable names
- Validation checks ID_PATTERN, SUBREDDIT_PATTERN, ENV_VAR_PATTERN, and REDDIT_HOSTS

## Concepts
- configuration schema validation
- Python dataclasses
- opportunity scanner config

_Importance: 3 · Confidence: 1_
