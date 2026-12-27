---
type: CommandRun
title: Inspected opportunity scanner signal constants and fixtures
description: Ran terminal command checking yaml version, signal tuples in model_client.py, and sample JSONL fixtures
resource: agentmemory://observation/obs_mxw2ydub_916cabb95ea9
tags: ["opportunity scanning", "signal-based classification", "help/noise/domain signal tuples", "intent classification", "commandrun"]
timestamp: 2026-12-20T16:48:28.307253+00:00
source: agentmemory
session_id: local-65caae594be4f335607465b9bcd81e42fc2acf25557cce807a49bf214d467f3b
importance: 5
confidence: 1
---
# Summary

A terminal command inspected the opportunity scanner's configuration by checking the PyYAML version, extracting signal constant tuples (_HELP_SIGNALS, _NOISE_SIGNALS, _DOMAIN_SIGNALS) from opportunity_scanner/model_client.py, and previewing fixtures/sample_input.jsonl. The output revealed the core detection logic: an opportunity is flagged when text contains help signals and domain signals but no noise signals, with intent further classified via problem/recommendation/workflow word groups. Two sample Reddit posts about CNC/laser cutting problems were shown as fixture data.

## Facts
- PyYAML version is 6.0.3
- _HELP_SIGNALS defined at line 220 in opportunity_scanner/model_client.py
- _NOISE_SIGNALS defined at line 250
- _DOMAIN_SIGNALS defined at line 271 covering CNC, laser cutting, woodworking terms (cnc, laser, dxf, svg, gcode, vcarve, lightburn, glowforge, etc.)
- Opportunity logic at line 296: is_opportunity = has_help and has_domain and not has_noise
- Intent classification uses _PROBLEM_WORDS, _RECOMMEND_WORDS, _WORKFLOW_WORDS signal groups
- Sample fixtures include laser DXF open paths issue and Onefinity post processor request from Reddit
- Command ran in /home/davec/.hermes/kanban/workspaces/t_8742a3cd/base with exit code 0

## Concepts
- opportunity scanning
- signal-based classification
- help/noise/domain signal tuples
- intent classification

## Files
- `opportunity_scanner/model_client.py`
- `fixtures/sample_input.jsonl`

_Importance: 5 · Confidence: 1_
