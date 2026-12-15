---
type: FileRead
title: Read Capability-Based Model Selection Reference
description: Reviewing requirements for intelligent model routing
resource: agentmemory://observation/obs_mxnqa5gn_a308d4e56bae
tags: ["capability-based model selection", "model routing", "difficulty classification", "tier-based scaling", "scoring algorithm", "fileread"]
timestamp: 2026-12-14T20:31:32.903684+00:00
source: agentmemory
session_id: local-50f9135d7eb99ad6483062ef312470c39b5d1e86df0aa25bdf02ae0ed2d224b6
importance: 8
confidence: 1
---
# Summary

The agent retrieved documentation outlining a more sophisticated model selection strategy. This replaces a simple list-based selection with a capability-based scoring system to ensure the most efficient model for a given task difficulty is used.

## Facts
- The current `pick_model()` implementation is flawed because it only returns the first model in a list, making other candidates redundant.
- The router must score models based on metadata including tier (1=fast, 2=balanced, 3=capable), tools capability, context length, and VRAM requirements.
- Scoring logic should favor the smallest adequate model first to save resources.
- Difficulty classification (trivial, medium, hard) should drive the target tier selection.
- Proposed scoring formula penalizes tier mismatch, tool inadequacy, short context, and unsuitable task types.

## Concepts
- capability-based model selection
- model routing
- difficulty classification
- tier-based scaling
- scoring algorithm

## Files
- `/Users/davec/.hermes/shared-skills/autonomous-ai-agents/model-selection-routing/references/capability-scoring.md`

_Importance: 8 · Confidence: 1_
