---
type: Search
title: Search for confidence/threshold patterns in classify optimizer script
description: Search of optimize.py for "0\.80|0\.8|confidence" (context=10, limit=40)
resource: agentmemory://observation/obs_muuwrlfj_5a4980fb5ec8
tags: ["Python subprocess orchestration", "regex output parsing", "confidence threshold", "MCP server classification", "YAML config providers", "classify.py / router.py pipeline", "search"]
timestamp: 2026-10-05T07:08:20.669161+00:00
source: agentmemory
session_id: 20261005_012759_d8e5b3
importance: 4
confidence: 1
---
# Summary

A content search was run over optimize.py to locate confidence threshold and numeric 0.8-style constants used by the autonomous AI agents skill classifier. Results were heavily truncated (40 of 154 matches), but revealed the script's architecture: it shells out to classify.py and router.py and regex-parses their stdout for server lists, confidence scores, labels, and routing decisions.

## Facts
- Search pattern "0\.80|0\.8|confidence" matched 154 occurrences in /Volumes/alpha/sources/hermes-knowledge/skills/autonomous-ai-agents/classify/scripts/optimize.py; results truncated at limit 40, so 154 is a lower bound.
- optimize.py contains run_classify(prompt) which executes classify.py via subprocess (sys.executable, timeout=60) and parses stdout with regex: "Suggested servers\s*:\s*(.+)" for server list, "Confidence\s*:\s*([0-9.]+)" for confidence float, and "Classified label\s*:\s*(\S+)" for label.
- run_classify returns a dict with keys "label", "confidence", and "servers"; on non-zero exit code it returns {"error": stderr or "classify failed"}; "(none — all MCP servers would be disabled)" is treated as an empty server list.
- optimize.py also contains run_route(prompt) which executes router.py with "--no-api" (to avoid live Ollama call) and parses MODEL/PROVIDER from stdout, also with timeout=60.
- Lines 89-95 show a helper that loads YAML config via yaml.safe_load and returns the keys of cfg["providers"], falling back to an empty set on any exception.

## Concepts
- Python subprocess orchestration
- regex output parsing
- confidence threshold
- MCP server classification
- YAML config providers
- classify.py / router.py pipeline

## Files
- `/Volumes/alpha/sources/hermes-knowledge/skills/autonomous-ai-agents/classify/scripts/optimize.py`

_Importance: 4 · Confidence: 1_
