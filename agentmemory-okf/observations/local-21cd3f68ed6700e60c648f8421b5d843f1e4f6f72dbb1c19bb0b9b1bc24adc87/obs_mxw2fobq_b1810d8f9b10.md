---
type: file_write
title: Wrote opportunity-demo config.yaml
description: Scratch demo config for multi-source web opportunity ingestion
resource: agentmemory://observation/obs_mxw2fobq_b1810d8f9b10
tags: ["YAML configuration", "opportunity ingestion pipeline", "source deduplication", "dry-run demo", "file_write"]
timestamp: 2026-12-20T16:33:55.430674+00:00
source: agentmemory
session_id: local-21cd3f68ed6700e60c648f8421b5d843f1e4f6f72dbb1c19bb0b9b1bc24adc87
importance: 5
confidence: 1
---
# Summary

Wrote the YAML configuration for an "opportunity-demo" dry run that ingests from three web sources (live HN RSS, static example.com HTML, and a deliberately unreachable endpoint to test failure isolation) and classifies items into five maker-business topics. The config sets scheduling, dedup, and per-source limits for the demo pipeline.

## Facts
- Created /home/davec/.hermes/cache/scratch/opportunity-demo/config.yaml (1019 bytes)
- Config version 1, timezone America/Chicago, run_hour 7, output_dir /home/davec/.hermes/cache/scratch/opportunity-demo/out
- max_items_per_source 5, rate_limit_delay_seconds 0, dedupe_window_days 30
- Sources: web-hn-rss (HN frontpage RSS with keywords AI/CAD/Show HN, max 3), web-example-html (example.com static HTML), web-unreachable (deliberately unreachable 127.0.0.1:9/nope)
- Topics: laser-cutting, cnc, sign-making, cabinetry, automation
- Lint status ok, verified write

## Concepts
- YAML configuration
- opportunity ingestion pipeline
- source deduplication
- dry-run demo

## Files
- `/home/davec/.hermes/cache/scratch/opportunity-demo/config.yaml`

_Importance: 5 · Confidence: 1_
