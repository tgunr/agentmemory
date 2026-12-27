---
type: FileRead
title: Read optimize.py lines 45-104 (classifier orchestration)
description: Partial read of autonomous-ai-agents classify skill optimizer, showing script paths and Hermes home resolution logic
resource: agentmemory://observation/obs_mtlou94q_bd07b2bd3380
tags: ["Hermes home resolution", "model selection routing", "classify.py / apply_classify.py orchestration", "YAML config providers parsing", "subprocess invocation with timeout", "fileread"]
timestamp: 2026-09-03T15:36:49.848442+00:00
source: agentmemory
session_id: 20260830_105235_9cc2d6
importance: 3
confidence: 1
---
# Summary

The read exposed the top portion of optimize.py, revealing how the optimizer locates the Hermes home and the classify/apply/router scripts it invokes. This matters because the optimizer caches suggestions and reads providers from the same config.yaml the gateway applies, avoiding divergence from profile-local configs.

## Facts
- File /Users/davec/.hermes/skills/autonomous-ai-agents/classify/scripts/optimize.py has 349 total lines and 14115 bytes; this read covered lines 45-104.
- Script defines SKILL_DIR, CLASSIFY_SCRIPT (classify.py), APPLY_SCRIPT (apply_classify.py), and ROUTER_SCRIPT pointing to ../../model-selection-routing/scripts/router.py.
- Imports argparse, json, re, subprocess, sys, pathlib.Path, and get_hermes_home from _hermes_home.py.
- Comment states get_hermes_home() is the single source of truth for Hermes home (HERMES_HOME env, else ~/.hermes), mirroring core's get_hermes_home().
- Warning noted: live config is get_hermes_home()/"config.yaml" (same file apply_classify.py writes); profiles/<name>/config.yaml may be invisible when HERMES_HOME is root, so must not be guessed.
- _store_path() returns get_hermes_home()/".optimize_last.json"; STORE is computed at import time.
- _configured_providers() reads providers keys from live config.yaml via yaml.safe_load, returning a set, with exceptions swallowed returning empty set.
- run_classify(prompt) runs classify.py via subprocess with sys.executable, capture_output=True, text=True, timeout=60, and returns {"error": stderr or "classify failed"} on non-zero exit.

## Concepts
- Hermes home resolution
- model selection routing
- classify.py / apply_classify.py orchestration
- YAML config providers parsing
- subprocess invocation with timeout

## Files
- `/Users/davec/.hermes/skills/autonomous-ai-agents/classify/scripts/optimize.py`
- `/Users/davec/.hermes/skills/autonomous-ai-agents/classify/scripts/classify.py`
- `/Users/davec/.hermes/skills/autonomous-ai-agents/classify/scripts/apply_classify.py`
- `/Users/davec/.hermes/model-selection-routing/scripts/router.py`
- `/Users/davec/.hermes/skills/autonomous-ai-agents/classify/scripts/_hermes_home.py`

_Importance: 3 · Confidence: 1_
