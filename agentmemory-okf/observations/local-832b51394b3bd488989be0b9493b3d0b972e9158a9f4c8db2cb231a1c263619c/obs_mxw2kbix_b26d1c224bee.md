---
type: CommandRun
title: Opportunity scanner CLI backcompat and live classification test
description: Verified config.example.yaml and classified 2 sample items in workspace t_2f9f127b
resource: agentmemory://observation/obs_mxw2kbix_b26d1c224bee
tags: ["CLI backcompat", "opportunity scanner", "lead classification", "config.example.yaml", "commandrun"]
timestamp: 2026-12-20T16:37:32.121372+00:00
source: agentmemory
session_id: local-832b51394b3bd488989be0b9493b3d0b972e9158a9f4c8db2cb231a1c263619c
importance: 5
confidence: 1
---
# Summary

A terminal command tested the opportunity scanner's config CLI backcompat and live model classification on a sample input. Both succeeded: config validated with 8 sources/topics, and exactly 2 leads were classified and written to /tmp/leads_live2.jsonl with no errors.

## Facts
- Ran python3 -m opportunity_scanner config.example.yaml: OK, 8 sources (5 enabled), 8 topics, runs at 07:00 America/Chicago, output /home/davec/opportunities
- Ran classify with --input fixtures/sample_input.jsonl --output /tmp/leads_live2.jsonl --limit 2 --debug
- Result: classified 2 items -> 2 leads, 0 errors, 0 skipped; wrote 2 leads to /tmp/leads_live2.jsonl
- Leads: reddit-lasercutting (DXF open paths/LightBurn) and reddit-cnc (VCarve post processor for Onefinity)
- Exit code 0, no error, duration 71903ms

## Concepts
- CLI backcompat
- opportunity scanner
- lead classification
- config.example.yaml

## Files
- `/home/davec/.hermes/kanban/workspaces/t_2f9f127b/config.example.yaml`
- `/home/davec/.hermes/kanban/workspaces/t_2f9f127b/fixtures/sample_input.jsonl`
- `/tmp/leads_live2.jsonl`

_Importance: 5 · Confidence: 1_
