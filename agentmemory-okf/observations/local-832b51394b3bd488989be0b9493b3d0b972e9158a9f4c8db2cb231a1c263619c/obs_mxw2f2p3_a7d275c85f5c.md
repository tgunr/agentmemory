---
type: file_write
title: Deterministic lead scoring unit tests written
description: Python unittest module for opportunity_scanner scoring components
resource: agentmemory://observation/obs_mxw2f2p3_a7d275c85f5c
tags: ["unit testing", "lead scoring", "topic matching", "deterministic testing", "opportunity_scanner", "file_write"]
timestamp: 2026-12-20T16:33:27.399331+00:00
source: agentmemory
session_id: local-832b51394b3bd488989be0b9493b3d0b972e9158a9f4c8db2cb231a1c263619c
importance: 5
confidence: 1
---
# Summary

A Python unittest file for deterministic lead scoring was written for the opportunity_scanner package. It tests topic matching, intent scoring, sellability scoring, and related components using a fixed reference timestamp of 2026-12-20 16:00 UTC. The hook completed successfully in 232ms.

## Facts
- Test file covers match_topics, intent_points, sellable_points, score_item, topic_score, recency_points, and sellable_points
- Reference time NOW = datetime(2026, 12, 20, 16, 0, tzinfo=timezone.utc) used for deterministic recency tests
- MatchTopicsTests validates keyword matching, short-token ambiguity, multiword keyword substring matching, and weight/match_ratio recording
- ComponentTests validates intent_points ordering (problem_report > question > recommendation_request > manual_workflow > none/bogus/None)
- Declared test run command: python3 -m unittest discover -s tests -v
- Hook status: ok, duration 232ms, task_id a6e7c928-02a0-49ff-99ff-3c796c031d9d

## Concepts
- unit testing
- lead scoring
- topic matching
- deterministic testing
- opportunity_scanner

_Importance: 5 · Confidence: 1_
