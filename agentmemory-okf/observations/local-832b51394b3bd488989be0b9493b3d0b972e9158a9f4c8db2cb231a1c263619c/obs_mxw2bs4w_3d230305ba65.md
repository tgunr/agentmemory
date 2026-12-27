---
type: CommandRun
title: Offline opportunity scan produced 7 leads from 12 items
description: CLI classification run on fixtures/sample_input.jsonl with offline mode and fixed timestamp
resource: agentmemory://observation/obs_mxw2bs4w_3d230305ba65
tags: ["opportunity_scanner CLI", "offline classification", "lead scoring", "JSONL output", "commandrun"]
timestamp: 2026-12-20T16:30:53.744442+00:00
source: agentmemory
session_id: local-832b51394b3bd488989be0b9493b3d0b972e9158a9f4c8db2cb231a1c263619c
importance: 4
confidence: 1
---
# Summary

An offline CLI classification run processed a 12-item sample and emitted 7 lead records with no errors. The fixed timestamp and offline flags support dry-run or offline evaluation. The leads were written to /tmp/leads_offline.jsonl for downstream use.

## Facts
- Command ran in /home/davec/.hermes/kanban/workspaces/t_2f9f127b using python3 -m opportunity_scanner classify.
- Inputs: fixtures/sample_input.jsonl; output: /tmp/leads_offline.jsonl; options included --offline --debug and --now 2026-12-20T16:00:00Z.
- Exit code was 0 with no error message; output reported 12 items classified into 7 leads, 0 errors, and 5 skipped.
- Lead scores and sources: 84 reddit-cabinetry (cut lists in a spreadsheet, nesting by hand); 83 reddit-lasercutting (DXF open paths and LightBurn won't cut them); 80 reddit-cnc (need post processor for VCarve to Onefinity); 71 reddit-cnc (GRBL error 9 on homing, machine won't move); 59 reddit-woodworking (recommend software to automate quoting); 56 reddit-lasercutting (how to account for kerf when making inlays); 54 reddit-signshop (client sends JPG, redraw every logo by hand).
- The run wrote 7 lead records to /tmp/leads_offline.jsonl.

## Concepts
- opportunity_scanner CLI
- offline classification
- lead scoring
- JSONL output

## Files
- `/tmp/leads_offline.jsonl`
- `fixtures/sample_input.jsonl`

_Importance: 4 · Confidence: 1_
