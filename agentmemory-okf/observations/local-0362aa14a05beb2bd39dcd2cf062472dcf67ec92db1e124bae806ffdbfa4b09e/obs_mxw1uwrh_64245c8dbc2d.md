---
type: FileRead
title: README for opportunity scanner configuration layer
description: Read README.md from kanban workspace t_c9a13b5c
resource: agentmemory://observation/obs_mxw1uwrh_64245c8dbc2d
tags: ["configuration validation", "Python dataclasses", "opportunity scanner", "fail loudly validation", "no secrets in config", "fileread"]
timestamp: 2026-12-20T16:17:46.589947+00:00
source: agentmemory
session_id: local-0362aa14a05beb2bd39dcd2cf062472dcf67ec92db1e124bae806ffdbfa4b09e
importance: 4
confidence: 1
---
# Summary

The agent read the README for an opportunity scanner configuration layer package. The document describes config schema, validation, and usage for a tool that watches maker/CNC/laser/sign/cabinet communities to convert problem threads into sales leads. It reveals architectural decisions around secret handling, fail-fast validation, unknown-key rejection, and code-based defaults.

## Facts
- File path: /home/davec/.hermes/kanban/workspaces/t_c9a13b5c/README.md
- Package is the config layer only; collectors, classifier, and daily runner are separate consumers
- Layout: config.example.yaml, docs/CONFIG.md, opportunity_scanner/config.py (dataclasses, defaults, validate(), load_config(), CLI), tests/test_config.py (39 tests)
- Design rules: no secrets in config (auth_env references env vars), fail loudly/completely with path and hint, unknown keys are errors with "did you mean" suggestions, defaults live in code (DEFAULTS), validation is pure (no network/fs writes)
- Items normalized as {source_id, source_type, url, title, text, author, created_utc, fetched_at}; classifier scores against config.topics (TopicConfig.keywords, .skills, .weight)
- File stats: 73 lines, 2709 bytes, not truncated, read ok in 64ms

## Concepts
- configuration validation
- Python dataclasses
- opportunity scanner
- fail loudly validation
- no secrets in config

## Files
- `/home/davec/.hermes/kanban/workspaces/t_c9a13b5c/README.md`

_Importance: 4 · Confidence: 1_
