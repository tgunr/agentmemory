---
type: CommandRun
title: MCP low-confidence classify run and PERMANENT_SERVERS inspection
description: Ran optimize.py explain query and grepped apply_classify.py for permanent server set
resource: agentmemory://observation/obs_muuwvyh7_877f6a96e542
tags: ["MCP server classification", "confidence threshold 0.80", "PERMANENT_SERVERS pinned set", "classify optimize script", "commandrun"]
timestamp: 2026-10-05T07:11:44.193809+00:00
source: agentmemory
session_id: 20261005_012759_d8e5b3
importance: 5
confidence: 1
---
# Summary

The agent executed a shell command that ran the classify optimize script with an explain query, extracted the MCP SERVERS section showing a low-confidence basic-memory result, and inspected apply_classify.py to reveal the permanent server set containing agentmemory and apple-mcp. This matters because it shows how low-confidence MCP classifications are treated as advisory and which servers are permanently pinned regardless of classification output.

## Facts
- Low-confidence run for "explain what the Hermes memory graph is" returned MCP server basic-memory with confidence 0.75, below the 0.80 threshold, marked advisory only
- PERMANENT_SERVERS = {"agentmemory", "apple-mcp"} is defined at line 58 of apply_classify.py
- Line 98 computes requested = enabled_set | PERMANENT_SERVERS; line 111 checks if name in PERMANENT_SERVERS
- Command required user approval after Tirith security scan flagged nested executable body as HIGH risk
- Python interpreter used: /Users/davec/.hermes/hermes-agent/.venv/bin/python3
- Scripts located under ~/sources/hermes-knowledge/skills/autonomous-ai-agents/classify/scripts/

## Concepts
- MCP server classification
- confidence threshold 0.80
- PERMANENT_SERVERS pinned set
- classify optimize script

## Files
- `/Users/davec/.hermes/hermes-agent/.venv/bin/python3`
- `~/sources/hermes-knowledge/skills/autonomous-ai-agents/classify/scripts/optimize.py`
- `~/sources/hermes-knowledge/skills/autonomous-ai-agents/classify/scripts/apply_classify.py`

_Importance: 5 · Confidence: 1_
