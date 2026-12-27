---
type: Search
title: Found OpenRouter Decisions API asker implementation
description: Searched Python files for Decisions/decisions_url/openrouter_asker/asker patterns in hermes-agent
resource: agentmemory://observation/obs_mv2isrsd_d5c4b81f9449
tags: ["OpenRouter Decisions API", "openrouter_asker", "fake_asker", "JevCompactor", "search"]
timestamp: 2026-10-10T14:59:30.346742+00:00
source: agentmemory
session_id: 20261010_095645_2ba18c
importance: 5
confidence: 1
---
# Summary

A content search across Python files located the OpenRouter Decisions API integration in evals/compaction/jev_arm.py, including the OPENROUTER_DECISIONS_URL constant, the openrouter_asker factory, the JevCompactor class that invokes the asker, and a fake_asker test double. Related references to "Key Decisions" appear in context_compressor.py and teams_pipeline/pipeline.py. This establishes the asker pattern used for decision transport over OpenRouter's Decisions API.

## Facts
- evals/compaction/jev_arm.py line 40 defines OPENROUTER_DECISIONS_URL = "https://openrouter.ai/api/api/alpha/decisions"
- evals/compaction/jev_arm.py line 424-425 defines openrouter_asker(api_key, model, url, timeout) callable
- evals/compaction/jev_arm.py line 465 calls self.asker(state, questions) within JevCompactor
- evals/compaction/jev_arm.py line 549-550 defines fake_asker for deterministic offline tests
- evals/compaction/jev_arm.py line 560 exports openrouter_asker, fake_asker, JevCompactor, JevOptions, questions_for in __all__
- tests/evals/test_compaction_jev_arm.py imports JevCompactor, JevOptions, fake_asker, message_text from jev_arm
- agent/context_compressor.py lines 2127, 3721, 4248 reference "Decisions awaiting input" and "Key Decisions"
- plugins/teams_pipeline/pipeline.py line 90 formats "Key Decisions" from payload.key_decisions

## Concepts
- OpenRouter Decisions API
- openrouter_asker
- fake_asker
- JevCompactor

## Files
- `/Users/davec/.hermes/hermes-agent/evals/compaction/jev_arm.py`
- `/Users/davec/.hermes/hermes-agent/tests/evals/test_compaction_jev_arm.py`
- `/Users/davec/.hermes/hermes-agent/agent/context_compressor.py`
- `/Users/davec/.hermes/hermes-agent/plugins/teams_pipeline/pipeline.py`

_Importance: 5 · Confidence: 1_
