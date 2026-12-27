---
type: file_write
title: Lead scoring module for opportunity classifier
description: Deterministic 0-100 scoring with topic, intent, recency, sellable components
resource: agentmemory://observation/obs_mxw25dcq_aed2032101ce
tags: ["deterministic scoring", "lead scoring", "opportunity classifier", "dataclass", "file_write"]
timestamp: 2026-12-20T16:25:54.650928+00:00
source: agentmemory
session_id: local-832b51394b3bd488989be0b9493b3d0b972e9158a9f4c8db2cb231a1c263619c
importance: 6
confidence: 1
---
# Summary

Wrote a deterministic, explainable lead-scoring module where all components are computed from configuration plus model output, so results stay reproducible even with a stubbed model. Scoring combines topic keyword matching, intent strength, recency buckets, and sellable-plausibility into a 0-100 total.

## Facts
- Created a Python module implementing deterministic lead scoring (0-100) for an opportunity classifier
- Four components: topic_match (0-35), intent (0-30), recency (0-20), sellable (0-15); totals 100
- INTENT_POINTS: problem_report 30, question 25, recommendation_request 20, manual_workflow 15, none 0
- SELLABLE_POINTS: high 15, medium 9, low 4, none 0
- RECENCY_BUCKETS: 7 days 20, 30 days 15, 90 days 10, no date/older 5
- TopicMatch and ScoreBreakdown dataclasses; ScoreBreakdown.clamp() clamps total to 0-100
- match_topics returns (matches, topic_ids, skill_names) with de-duplicated skills in config order
- _keyword_regex does case-insensitive word-boundary matching for single words, substring for phrases

## Concepts
- deterministic scoring
- lead scoring
- opportunity classifier
- dataclass

_Importance: 6 · Confidence: 1_
