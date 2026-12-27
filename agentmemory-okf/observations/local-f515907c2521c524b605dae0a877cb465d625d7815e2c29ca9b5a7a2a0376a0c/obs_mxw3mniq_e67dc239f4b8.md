---
type: CommandRun
title: opportunity_scanner offline run produced output but JSON summary parsing failed
description: cd /home/davec/.hermes/cache/scratch/js-verify
resource: agentmemory://observation/obs_mxw3mniq_e67dc239f4b8
tags: ["opportunity_scanner", "offline run", "JSON log parsing", "pipeline exit code masking", "commandrun"]
timestamp: 2026-12-20T17:07:20.594100+00:00
source: agentmemory
session_id: local-f515907c2521c524b605dae0a877cb465d625d7815e2c29ca9b5a7a2a0376a0c
importance: 5
confidence: 1
---
# Summary

The opportunity_scanner was executed in offline mode against config.yaml; config validation succeeded and the run produced dated output artifacts (items, leads, reports, state files from 2026-12-20_110716), but the post-run JSON summary extraction failed because run.log does not start with valid JSON. The reported exit code 0 is misleading since it belongs to the final head/tail command in the pipeline, so the run should be treated as failed until re-run without piping to capture the real exit code.

## Facts
- Config validated OK: 11 sources (9 enabled), 8 topics, schedule 07:00 America/Chicago, output /home/davec/opportunities
- Scanner ran offline with --once, output-dir /home/davec/.hermes/cache/scratch/js-verify/out --quiet --json > run.log 2>&1
- Output dir created: items.jsonl, leads.jsonl, reports/ (2026-12-20_110716.csv/json/md, latest.csv/json/md), state/ (reddit-items.jsonl, reddit-state.json, run-state.json, web-state.json)
- JSON extraction from run.log failed: JSONDecodeError at line 1 column 2 — run.log does not begin with a JSON object
- EXIT 0 printed is the exit code of the last pipeline command (head), not the scanner; treat run as FAILED until re-run without pipe
- Tool duration 5037ms, tool status ok, no tool-level error

## Concepts
- opportunity_scanner
- offline run
- JSON log parsing
- pipeline exit code masking

## Files
- `/home/davec/.hermes/cache/scratch/js-verify/config.yaml`
- `/home/davec/.hermes/cache/scratch/js-verify/run.log`
- `/home/davec/.hermes/cache/scratch/js-verify/out`

_Importance: 5 · Confidence: 1_
