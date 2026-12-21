---
type: FileRead
title: Configuration reference documentation read
description: opportunity_scanner YAML/JSON config schema and validation rules
resource: agentmemory://observation/obs_mxw1qlk6_f684a0aa4067
tags: ["YAML configuration", "JSON configuration", "config validation", "opportunity_scanner", "schema", "fileread"]
timestamp: 2026-12-20T16:14:25.446030+00:00
source: agentmemory
session_id: local-7f4964dac6ac81cc585dc8931dce794b4dc8eab937c91d99d4ef31543c94daac
importance: 4
confidence: 1
---
# Summary

The agent read detailed configuration reference documentation for opportunity_scanner. It covers the supported file formats, validation behavior with exit codes, global schema fields, per-source configuration options, and CLI invocation patterns. This establishes how the scanner is configured, validated, and run.

## Facts
- Scanner reads YAML (.yaml/.yml) or JSON (.json); YAML parsed with yaml.safe_load, JSON parsed as JSON when extension is .json
- Validation exit codes: 0 valid, 2 invalid; warnings go to stderr and never fail a run
- Unknown keys are rejected with 'did you mean...?' suggestions
- Global fields: version (must be 1), timezone, run_hour (0-23), output_dir, max_items_per_source (>=1), rate_limit_delay_seconds (>=0), dedupe_window_days (>=1), user_agent, sources (required), topics (required)
- Source fields: id (required, unique, regex ^[a-z0-9][a-z0-9_-]{0,63}$), type (reddit or web), enabled, subreddit, url, include_keywords, exclude_keywords, max_items, notes, auth_env (env var name only, no secrets in file)
- Validation reports every problem at once, each prefixed with the path that caused it
- CLI: python -m opportunity_scanner config.yaml (human summary) or --json (resolved config as JSON)

## Concepts
- YAML configuration
- JSON configuration
- config validation
- opportunity_scanner
- schema

## Files
- `config.yaml`

_Importance: 4 · Confidence: 1_
