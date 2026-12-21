---
type: task
title: Opportunity-scanner configuration layer completed
description: kanban_complete task t_5539956c finished with 39 passing tests
resource: agentmemory://observation/obs_mxw1s8kg_fd0ace7aef79
tags: ["YAML config schema validation", "stdlib unittest", "environment variable authentication (auth_env)", "ScannerConfig data model", "opportunity scanner", "task"]
timestamp: 2026-12-20T16:15:41.920299+00:00
source: agentmemory
session_id: local-7f4964dac6ac81cc585dc8931dce794b4dc8eab937c91d99d4ef31543c94daac
importance: 7
confidence: 1
---
# Summary

The opportunity-scanner configuration layer was completed as kanban task t_5539956c. It includes a validated YAML/JSON schema, documentation, example config covering five subreddits, and 39 passing tests. The design enforces no hard-coded secrets and provides clear, path-prefixed error hints for invalid configs.

## Facts
- Built validated YAML/JSON schema in opportunity_scanner/config.py with defaults
- 39 stdlib unittest tests pass via python3 -m unittest discover -s tests -v
- Example config validates via CLI: python3 -m opportunity_scanner config.example.yaml -> exit 0, '8 sources (5 enabled), 8 topics'
- Deliberately broken config yields 14 path-prefixed hinted errors (exit 2)
- auth_env accepts only env-var names matching ^[A-Z][A-Z0-9_]{0,63}$, rejects secret-looking values; no hard-coded secrets
- Core topic IDs: laser-cutting, cnc, sign-making, cabinetry, automation
- Entry points: opportunity_scanner.load_config(path), opportunity_scanner.validate(mapping)
- Helpers: config.enabled_sources(), config.source_by_id(id), config.topic_by_id(id), config.effective_max_items(source), config.resolved_output_dir()
- ScannerConfig model fields: timezone, run_hour, output_dir, max_items_per_source, rate_limit_delay_seconds, dedupe_window_days, user_agent, sources, topics, warnings
- Deliverable tarball: dist/opportunity-scanner-config-layer-0.1.0.tar.gz stored at /home/davec/.hermes/kanban/attachments/t_5539956c/

## Concepts
- YAML config schema validation
- stdlib unittest
- environment variable authentication (auth_env)
- ScannerConfig data model
- opportunity scanner

## Files
- `/home/davec/.hermes/kanban/workspaces/t_5539956c/opportunity_scanner/config.py`
- `/home/davec/.hermes/kanban/workspaces/t_5539956c/opportunity_scanner/__init__.py`
- `/home/davec/.hermes/kanban/workspaces/t_5539956c/opportunity_scanner/__main__.py`
- `/home/davec/.hermes/kanban/workspaces/t_5539956c/config.example.yaml`
- `/home/davec/.hermes/kanban/workspaces/t_5539956c/docs/CONFIG.md`
- `/home/davec/.hermes/kanban/workspaces/t_5539956c/tests/test_config.py`
- `/home/davec/.hermes/kanban/workspaces/t_5539956c/README.md`
- `/home/davec/.hermes/kanban/workspaces/t_5539956c/pyproject.toml`
- `/home/davec/.hermes/kanban/workspaces/t_5539956c/dist/opportunity-scanner-config-layer-0.1.0.tar.gz`

_Importance: 7 · Confidence: 1_
