---
type: FileRead
title: Read README.md for opportunity scanner configuration layer
description: Configuration schema, defaults, validation, and documentation for daily opportunity scanner
resource: agentmemory://observation/obs_mxw1uy1q_5de6e13c74d5
tags: ["configuration layer", "config validation", "opportunity scanner", "maker communities", "secrets policy", "fail loudly validation", "Python dataclasses", "fileread"]
timestamp: 2026-12-20T16:17:48.254569+00:00
source: agentmemory
session_id: local-21cd3f68ed6700e60c648f8421b5d843f1e4f6f72dbb1c19bb0b9b1bc24adc87
importance: 3
confidence: 1
---
# Summary

Read the README for the opportunity scanner configuration layer, which documents config schema, defaults, validation, and usage for a daily scanner that monitors maker/CNC/laser/sign/cabinet communities for problems that could become sales leads. The package separates configuration from collectors, classifier, and runner, and enforces strict design rules such as no secrets in config files, fail-loud validation, unknown-key errors, code-based defaults, and pure validation with no network or filesystem writes.

## Facts
- Read /home/davec/.hermes/kanban/workspaces/t_a432cdc0/README.md via read_file; status ok, 73 lines, 2709 bytes
- Package is config layer only: dataclasses, defaults, validate(), load_config(), CLI in opportunity_scanner/config.py
- Scanner watches maker/CNC/laser/sign/cabinet communities for fixable problems (file prep, post processors, cut lists, automation) to convert threads into leads
- Example config validates OK: 8 sources (5 enabled), 8 topics, runs at 07:00 America/Chicago, output /home/davec/opportunities
- Design rules: no secrets in config (auth_env via env vars), fail loudly/completely, unknown keys are errors with suggestions, defaults in code not example, validation is pure
- tests/test_config.py has 39 tests covering example validation, defaults, error classes, JSON/YAML loading

## Concepts
- configuration layer
- config validation
- opportunity scanner
- maker communities
- secrets policy
- fail loudly validation
- Python dataclasses

## Files
- `/home/davec/.hermes/kanban/workspaces/t_a432cdc0/README.md`

_Importance: 3 · Confidence: 1_
