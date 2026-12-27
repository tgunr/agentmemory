---
type: FileRead
title: Read opportunity_scanner README.md
description: Project overview, quick start, and layout
resource: agentmemory://observation/obs_mxw33u5d_ac5528d8d043
tags: ["opportunity scanner", "configuration validation", "lead classification", "JSONL pipeline", "fileread"]
timestamp: 2026-12-20T16:52:42.721856+00:00
source: agentmemory
session_id: local-65caae594be4f335607465b9bcd81e42fc2acf25557cce807a49bf214d467f3b
importance: 2
confidence: 1
---
# Summary

The README describes a two-layer opportunity scanning package: validated configuration plus classification that turns normalized items into scored leads. It documents quick-start commands, expected offline fixture output, and the repository layout. This provides context for working with the package's config, classifier, scoring, and pipeline modules.

## Facts
- Package is "opportunity scanner" for maker/CNC/laser/sign/cabinet community problem threads
- Current layers are configuration and classification/scoring/pipeline
- Config validation command: python3 -m opportunity_scanner config.example.yaml
- Offline classification command uses fixtures/sample_input.jsonl and --offline
- Free model classification uses --limit 3
- Tests run with python3 -m unittest discover -s tests -v
- Offline fixture run classified 12 items into 7 leads, 0 errors, 5 skipped
- Layout includes config.py, classifier.py, scoring.py, pipeline.py, model_client.py, prompts, cli.py, fixtures, and tests

## Concepts
- opportunity scanner
- configuration validation
- lead classification
- JSONL pipeline

## Files
- `/home/davec/.hermes/kanban/workspaces/t_8742a3cd/base/README.md`

_Importance: 2 · Confidence: 1_
