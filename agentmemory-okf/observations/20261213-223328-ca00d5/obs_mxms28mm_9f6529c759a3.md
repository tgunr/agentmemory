---
type: CommandRun
title: Search for Hermes models
description: Filtering models by 'subq' or 'savant' keywords
resource: agentmemory://observation/obs_mxms28mm_9f6529c759a3
tags: ["model registry", "CLI filtering", "hermes models", "commandrun"]
timestamp: 2026-12-14T04:33:36.814829+00:00
source: agentmemory
session_id: 20261213_223328_ca00d5
importance: 2
confidence: 1
---
# Summary

The user attempted to list and filter specific AI models (subq or savant) using the hermes CLI. The command completed successfully but yielded no results, suggesting these specific model identifiers are not currently indexed or available in the hermes registry.

## Facts
- Command executed: hermes models 2>/dev/null | grep -i "subq\|savant" | head -20
- The command returned an empty output
- Exit code was 0, indicating successful execution but no matches found

## Concepts
- model registry
- CLI filtering
- hermes models

_Importance: 2 · Confidence: 1_
