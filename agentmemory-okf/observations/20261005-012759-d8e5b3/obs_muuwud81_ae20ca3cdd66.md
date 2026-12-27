---
type: file_edit
title: Added MCP_CONFIDENCE_GATE constant to optimize.py
description: Patch applied to /Volumes/alpha/sources/hermes-knowledge/skills/autonomous-ai-agents/classify/scripts/optimize.py
resource: agentmemory://observation/obs_muuwud81_ae20ca3cdd66
tags: ["MCP server configuration", "classifier confidence threshold", "apply safety guardrail", "file_edit"]
timestamp: 2026-10-05T07:10:29.998172+00:00
source: agentmemory
session_id: 20261005_012759_d8e5b3
importance: 6
confidence: 1
---
# Summary

A patch introduced MCP_CONFIDENCE_GATE = 0.80 to optimize.py to prevent low-confidence classifier suggestions from triggering applies that disable all non-suggested MCP servers. The change includes documentation explaining that 0.60 confidence is too risky because an apply flips the whole server set subject to PERMANENT_SERVERS. This is a safety guardrail for the autonomous agent classification pipeline.

## Facts
- Added MCP_CONFIDENCE_GATE = 0.80 constant after STORE = _store_path()
- Rationale: 0.60 confidence is a coin flip; applying flips the entire mcp_servers set and can silently disable working servers outside the suggestion
- Below the gate, print_suggestion() labels the run advisory-only
- Patch succeeded with lint status ok
- Warning: file was previously read with partial view pagination

## Concepts
- MCP server configuration
- classifier confidence threshold
- apply safety guardrail

## Files
- `/Volumes/alpha/sources/hermes-knowledge/skills/autonomous-ai-agents/classify/scripts/optimize.py`

_Importance: 6 · Confidence: 1_
