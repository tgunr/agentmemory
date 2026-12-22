---
type: file_edit
title: Remove ollama-launch from provider priority with rationale comments
description: models.yaml provider routing configuration
resource: agentmemory://observation/obs_muuwtrf1_aea487164d1d
tags: ["provider routing", "model selection", "YAML configuration", "model priority scoring", "file_edit"]
timestamp: 2026-10-05T07:10:01.738046+00:00
source: agentmemory
session_id: 20261005_012759_d8e5b3
importance: 6
confidence: 1
---
# Summary

The patch removed ollama-launch from the top of provider_priority in models.yaml and documented the architectural reason: the scoring function systematically penalized local models, causing degraded routing to small 1.5B models for agentic work. The comment serves as a future re-enablement guide, specifying that ollama-launch must be restored first and its priorities list must match actually installed models.

## Facts
- Removed `ollama-launch` from the `provider_priority` list; list is now kilocode, nous, openrouter
- Added comment block dated 2026-10-05 explaining ollama-launch is intentionally absent due to scoring function bias
- Scoring gives -6 for local models with target_tier <= 2 vs +8 for hosted tier <= 1, so local models lost tier-1/2 comparisons
- Registry had 20 models but only 8 installed; #1 priority ornith:9b was absent, degrading local routing to 1.5B models
- Re-enabling local routing requires restoring ollama-launch as first entry and fixing providers.ollama-launch.priorities to only installed models
- Verification command: python3 scripts/router.py "list folders in the workspace" # OLLAMA_AVAILABLE
- Lint status: ok; file modified: /Volumes/alpha/sources/hermes-knowledge/skills/autonomous-ai-agents/model-selection-routing/models.yaml

## Concepts
- provider routing
- model selection
- YAML configuration
- model priority scoring

## Files
- `/Volumes/alpha/sources/hermes-knowledge/skills/autonomous-ai-agents/model-selection-routing/models.yaml`

_Importance: 6 · Confidence: 1_
