---
type: FileRead
title: Opportunity scanner configuration layer README read
description: Read README.md from kanban workspace t_2f9f127b describing config schema and design
resource: agentmemory://observation/obs_mxw2i4er_b1cbbe609155
tags: ["configuration layer", "Python config validation", "dataclasses", "opportunity scanner", "fileread"]
timestamp: 2026-12-20T16:35:49.587158+00:00
source: agentmemory
session_id: local-832b51394b3bd488989be0b9493b3d0b972e9158a9f4c8db2cb231a1c263619c
importance: 4
confidence: 1
---
# Summary

A README.md was read from the kanban workspace t_2f9f127b documenting the opportunity scanner configuration layer. The document outlines the package's purpose, quick start commands, file layout, API usage from collectors, normalization schema, and strict design rules around validation and secrets handling.

## Facts
- README describes the opportunity scanner config layer, which watches maker/CNC/laser/sign/cabinet communities for problem threads to convert into leads
- Package is config layer only; collectors, classifier, and daily runner are separate consumers
- Example config validates with 8 sources (5 enabled), 8 topics; runs at 07:00 America/Chicago; output /home/davec/opportunities
- Layout includes config.example.yaml, docs/CONFIG.md, opportunity_scanner/config.py, tests/test_config.py (39 tests)
- Items normalized as {source_id, source_type, url, title, text, author, created_utc, fetched_at}; classifier scores against config.topics (keywords, skills, weight)
- Design rules: no secrets in config (auth_env env-var references), fail loudly and completely, unknown keys are errors with "did you mean" suggestions, defaults in code, validation is pure

## Concepts
- configuration layer
- Python config validation
- dataclasses
- opportunity scanner

## Files
- `/home/davec/.hermes/kanban/workspaces/t_2f9f127b/README.md`

_Importance: 4 · Confidence: 1_
