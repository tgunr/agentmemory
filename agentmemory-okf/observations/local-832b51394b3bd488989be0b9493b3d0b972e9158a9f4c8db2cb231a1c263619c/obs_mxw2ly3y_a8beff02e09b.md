---
type: CommandRun
title: Verified fresh extract of opportunity-scanner-classifier-0.2.0
description: Unittests pass and offline classify produces 7 leads from sample input
resource: agentmemory://observation/obs_mxw2ly3y_a8beff02e09b
tags: ["package verification", "offline classification", "opportunity scanner", "commandrun"]
timestamp: 2026-12-20T16:38:48.046104+00:00
source: agentmemory
session_id: local-832b51394b3bd488989be0b9493b3d0b972e9158a9f4c8db2cb231a1c263619c
importance: 4
confidence: 1
---
# Summary

Verified a fresh extraction of the opportunity-scanner-classifier 0.2.0 package. All unit tests pass and offline classification of the sample input yields 7 leads with no errors, confirming the packaged artifact works end-to-end outside the source tree.

## Facts
- Extracted /home/davec/.hermes/kanban/workspaces/t_2f9f127b/dist/opportunity-scanner-classifier-0.2.0.tar.gz to /tmp/opp_verify.ngKLxT
- python3 -m unittest discover -s tests passed (OK)
- Offline classify: 12 items -> 7 leads, 0 errors, 5 skipped
- Top lead score 84 (reddit-cabinetry: cut lists/nesting); other leads scores 80, 80, 71, 59, 56, 54
- Output written to /tmp/opp_verify.ngKLxT/leads.jsonl
- Config example reports 8 sources (5 enabled), 8 topics, runs at 07:00 America/Chicago, output /home/davec/opportunities

## Concepts
- package verification
- offline classification
- opportunity scanner

## Files
- `/home/davec/.hermes/kanban/workspaces/t_2f9f127b/dist/opportunity-scanner-classifier-0.2.0.tar.gz`

_Importance: 4 · Confidence: 1_
