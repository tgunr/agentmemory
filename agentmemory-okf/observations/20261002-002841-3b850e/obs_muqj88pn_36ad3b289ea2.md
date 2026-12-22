---
type: task
title: Kanban task t_78016498: independently verify tag CRUD and persistence claims
description: post_tool_call hook for kanban_show
resource: agentmemory://observation/obs_muqj88pn_36ad3b289ea2
tags: ["tag CRUD verification", "sidecar persistence", "tag precedence", "imgtagplus", "task"]
timestamp: 2026-10-02T05:38:18.008500+00:00
source: agentmemory
session_id: 20261002_002841_3b850e
importance: 7
confidence: 1
---
# Summary

A kanban verification card was displayed, tasking an independent falsification of claimed tag system implementation at commit 44d8d12. The card details five acceptance criteria plus adversarial checks spanning HTTP API behavior, sidecar atomicity, concurrency locks, XMP preservation, and line-ending hygiene. No implementation work has occurred yet; this is a discovery of verification scope.

## Facts
- Task ID: t_78016498
- Title: Independently verify tag CRUD, persistence, precedence, and scan-time feedback
- This is a verification card, not an implementation card
- Implementation claimed at commit 44d8d12 on feature/classification in /Users/davec/Desktop/DXF/imgtagplus-fork
- Claimed test result: 108 passed, 0 failed using .venv/bin/python -m pytest -o addopts="" -q
- Five criteria to verify: CRUD for derived/user tags, persistence without dropping derived_tags, category/asset identifier validation, four-level precedence with sticky deletions, analyzer feedback on rescan
- Adversarial checks include HTTP TestClient endpoints, bare axis string vs record deletion, atomic sidecar writes, image lock serialization, XMP dc:subject preservation, EOL churn check (~555/23 numstat)
- Deliverable: verdict per criterion (pass/fail/partial) with commands run

## Concepts
- tag CRUD verification
- sidecar persistence
- tag precedence
- imgtagplus

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork`

_Importance: 7 · Confidence: 1_
