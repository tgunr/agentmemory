---
type: FileRead
title: Read optimize.py classifier wrappers section
description: Lines 71-161 of optimize.py showing store path, providers, classify/route runners, and suggestion printer
resource: agentmemory://observation/obs_mu77ofug_bde829e7434e
tags: ["subprocess orchestration", "output parsing", "MCP server classification", "fileread"]
timestamp: 2026-09-18T17:07:21.014556+00:00
source: agentmemory
session_id: 20260830_105235_9cc2d6
importance: 4
confidence: 1
---
# Summary

Continued reading optimize.py, covering the classifier wrapper functions that orchestrate classify.py and router.py subprocesses and parse their output. These helpers feed the /optimize suggestion flow and store results for later re-apply.

## Facts
- _store_path() returns get_hermes_home() / ".optimize_last.json" to cache suggestions across sessions
- _configured_providers() reads get_hermes_home()/config.yaml and returns set of keys under the providers: block
- run_classify(prompt) invokes classify.py via subprocess and parses "Suggested servers", "Confidence", "Classified label" from stdout
- run_route(prompt) invokes router.py with --no-api and parses TASK_TYPE, TARGET_TIER, PROVIDER, MODEL, REASON, COST_SIGNAL
- print_suggestion formats model/provider and MCP server sections for /optimize output

## Concepts
- subprocess orchestration
- output parsing
- MCP server classification

## Files
- `/Users/davec/.hermes/skills/autonomous-ai-agents/classify/scripts/optimize.py`

_Importance: 4 · Confidence: 1_
