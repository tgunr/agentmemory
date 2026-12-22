---
type: file_write
title: Wrote optimize.py combining model routing and MCP classification
description: Hermes skill script at autonomous-ai-agents/classify/scripts/optimize.py
resource: agentmemory://observation/obs_mtf9yvcj_dc1144cb61d4
tags: ["model routing", "MCP server classification", "Hermes active profile config", "suggest-only workflow with apply choice", "clasificación de servidores MCP", "file_write"]
timestamp: 2026-08-30T03:53:53.967918+00:00
source: agentmemory
session_id: 20260829_222726_fc5140
importance: 6
confidence: 1
---
# Summary

A new Python script optimize.py was created that runs both model selection routing and MCP server classification in a single pass, prints a unified suggestion, caches it per-profile, and offers apply/modify/reject choices. It includes a model guard to avoid emitting doomed /model commands for unconfigured providers. The write was verified and passed linting.

## Facts
- Wrote 14,752 bytes to /Users/davec/.hermes/skills/autonomous-ai-agents/classify/scripts/optimize.py
- Write verified, lint status ok, directories created as needed
- Script ports model-selection-routing and classify into one unified pass
- Caches last suggestion under active profile at .optimize_last.json for re-apply
- Model guard checks provider exists in active profile config.yaml before emitting /model command
- Suggest-only by default; --apply writes MCP flags via apply_classify.py and prints /model command

## Concepts
- model routing
- MCP server classification
- Hermes active profile config
- suggest-only workflow with apply choice
- clasificación de servidores MCP

## Files
- `/Users/davec/.hermes/skills/autonomous-ai-agents/classify/scripts/optimize.py`

_Importance: 6 · Confidence: 1_
