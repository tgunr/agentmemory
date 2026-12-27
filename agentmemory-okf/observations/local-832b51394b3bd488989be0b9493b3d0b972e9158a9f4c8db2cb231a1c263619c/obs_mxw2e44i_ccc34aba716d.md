---
type: CommandRun
title: Processed scored leads from JSONL via terminal
description: Ran a Python one-liner to pretty-print lead fields from /tmp/leads_live.jsonl
resource: agentmemory://observation/obs_mxw2e44i_ccc34aba716d
tags: ["JSONL processing", "lead scoring and qualification", "file-prep service matching", "commandrun"]
timestamp: 2026-12-20T16:32:42.594409+00:00
source: agentmemory
session_id: local-832b51394b3bd488989be0b9493b3d0b972e9158a9f4c8db2cb231a1c263619c
importance: 4
confidence: 1
---
# Summary

A terminal command parsed /tmp/leads_live.jsonl line-by-line, printing structured fields for two scored sales leads. The output confirms lead qualification data including scores, matched skills, and topic tags, indicating a DXF file-prep opportunity and a VCarve/Onefinity post-processor opportunity.

## Facts
- Command ran in /home/davec/.hermes/kanban/workspaces/t_2f9f127b
- Input file was /tmp/leads_live.jsonl, piped to python3 reading stdin
- Two lead records were extracted with fields: title, score, summary, problem, suggested_solution, skills_matched, why, topic_ids
- Lead 1: "DXF has open paths and LightBurn won't cut them", score 83, topics: laser-cutting, automation, dxf-file-prep
- Lead 2: "Need a post processor for VCarve to my Onefinity", score 75, topics: cnc, electronics-control
- Command exited with code 0, no error

## Concepts
- JSONL processing
- lead scoring and qualification
- file-prep service matching

## Files
- `/tmp/leads_live.jsonl`

_Importance: 4 · Confidence: 1_
