---
type: FileRead
title: Read optimize.py combined routing+classification script
description: Classify skill's unified model routing + MCP server suggestion tool
resource: agentmemory://observation/obs_mu77bnga_4046eb4e1f70
tags: ["model routing", "MCP server classification", "provider guard", "suggestion cache", "fileread"]
timestamp: 2026-09-18T16:57:24.342417+00:00
source: agentmemory
session_id: 20260830_105235_9cc2d6
importance: 5
confidence: 1
---
# Summary

Read the first ~86 lines of optimize.py, the combined model routing and MCP classification entry point. It orchestrates router.py and classify.py, guards model suggestions against providers configured in the live config.yaml, and caches the last suggestion for re-application. Output was truncated mid-function.

## Facts
- File path: /Users/davec/.hermes/skills/autonomous-ai-agents/classify/scripts/optimize.py
- Combines model-selection-routing (router.py) and classify (classify.py) into one pass
- Runs both classifiers, prints unified suggestion, saves prompt+suggestion to disk
- Interactive choices: [a] apply writes MCP flags + prints /model command, [m] modify edits server set then apply, [r] reject discards
- Cache supports --last (show), --apply-last (re-apply), --last --modify (edit then apply)
- Model guard: checks suggested provider exists in active profile config.yaml providers: block before emitting /model command; otherwise prints SKIPPED
- SUGGEST-only by default; --apply writes MCP flags via apply_classify.py targeting ACTIVE PROFILE config the desktop panel reads
- Cache path: get_hermes_home()/.optimize_last.json (from _hermes_home import)
- CLI flags: --apply, --enable (override MCP set), --list (show maps and exit)
- STORE resolved at import time via _store_path()

## Concepts
- model routing
- MCP server classification
- provider guard
- suggestion cache

## Files
- `/Users/davec/.hermes/skills/autonomous-ai-agents/classify/scripts/optimize.py`

_Importance: 5 · Confidence: 1_
