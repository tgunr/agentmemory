---
type: file_write
title: Wrote opportunity scanner config layer README
description: write_file created /home/davec/.hermes/kanban/workspaces/t_5539956c/README.md
resource: agentmemory://observation/obs_mxw1qlkd_dd91a030be68
tags: ["configuration layer", "YAML config validation", "opportunity scanner", "fail-fast validation", "file_write"]
timestamp: 2026-12-20T16:14:25.453450+00:00
source: agentmemory
session_id: local-7f4964dac6ac81cc585dc8931dce794b4dc8eab937c91d99d4ef31543c94daac
importance: 5
confidence: 1
---
# Summary

A README.md was written documenting the configuration layer for an opportunity scanner package. It defines the config schema, validation behavior, file layout, and usage pattern for collectors, establishing that collectors/classifier/runner are separate pieces consuming objects from this config package.

## Facts
- Tool: write_file, path: /home/davec/.hermes/kanban/workspaces/t_5539956c/README.md, bytes_written: 2709, status: ok
- README documents the opportunity scanner configuration layer: config schema, defaults, validation, and CLI for a daily lead-generation scanner targeting maker/CNC/laser/sign/cabinet communities
- Package layout: config.example.yaml, docs/CONFIG.md, opportunity_scanner/config.py (dataclasses, validate(), load_config(), CLI), tests/test_config.py (39 tests)
- Design rules: no secrets in config (env-var references via auth_env), fail loudly/completely, unknown keys are errors with did-you-mean suggestions, defaults live in code (DEFAULTS), validation is pure (no network/fs writes)
- Collectors/classifier/daily runner are separate consumers; items normalized as {source_id, source_type, url, title, text, author, created_utc, fetched_at} and scored against config.topics

## Concepts
- configuration layer
- YAML config validation
- opportunity scanner
- fail-fast validation

## Files
- `/home/davec/.hermes/kanban/workspaces/t_5539956c/README.md`

_Importance: 5 · Confidence: 1_
