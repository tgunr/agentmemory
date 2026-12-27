---
type: FileRead
title: Read opportunity_scanner __init__.py public API
description: /home/davec/.hermes/kanban/workspaces/t_8742a3cd/base/opportunity_scanner/__init__.py
resource: agentmemory://observation/obs_mxw2qwy7_f507614dd6b2
tags: ["Python package __init__", "public API re-exports", "opportunity scanner", "lead classification", "fileread"]
timestamp: 2026-12-20T16:42:39.823595+00:00
source: agentmemory
session_id: local-65caae594be4f335607465b9bcd81e42fc2acf25557cce807a49bf214d467f3b
importance: 4
confidence: 1
---
# Summary

The agent read the opportunity_scanner package's __init__.py, which defines the public API surface for a two-layer lead scanning system. The module re-exports configuration loading/validation and classification components from six submodules, exposing version 0.2.0 with 37 named exports in __all__.

## Facts
- File is __init__.py for opportunity_scanner package, version 0.2.0, 92 lines, 2157 bytes
- Package has two layers: configuration (load_config, validate in config.py) and classification (LeadClassifier in classifier.py/scoring.py/pipeline.py)
- Re-exports symbols from classifier, config, model_client, pipeline, prompts, and scoring submodules
- __all__ lists 37 exported names including CORE_TOPICS, DEFAULTS, PROMPT_VERSION, error classes, model clients, and pipeline functions
- Public entry points shown: load_config, ConfigError, LeadClassifier, Item, HermesModelClient, run, score_item, write_leads_jsonl

## Concepts
- Python package __init__
- public API re-exports
- opportunity scanner
- lead classification

## Files
- `/home/davec/.hermes/kanban/workspaces/t_8742a3cd/base/opportunity_scanner/__init__.py`

_Importance: 4 · Confidence: 1_
