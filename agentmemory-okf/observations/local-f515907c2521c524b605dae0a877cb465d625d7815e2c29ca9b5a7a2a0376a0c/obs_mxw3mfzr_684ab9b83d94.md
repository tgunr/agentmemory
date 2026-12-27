---
type: FileRead
title: opportunity-scanner config.yaml content returned
description: post_tool_call hook output for task 1d1e6b0e-189c-44e8-abfb-9ef02c38bf0a
resource: agentmemory://observation/obs_mxw3mfzr_684ab9b83d94
tags: ["YAML configuration file", "opportunity scanner", "RSS/Reddit source monitoring", "keyword filtering and dedupe window", "fileread"]
timestamp: 2026-12-20T17:07:10.839296+00:00
source: agentmemory
session_id: local-f515907c2521c524b605dae0a877cb465d625d7815e2c29ca9b5a7a2a0376a0c
importance: 5
confidence: 1
---
# Summary

The post_tool_call hook returned the full content of a live opportunity-scanner YAML configuration file. It configures Reddit and web/RSS source monitoring with include/exclude keywords for laser cutting, CNC, sign shop, cabinetry, and woodworking opportunities, plus topic definitions mapping keywords to skills. Two web sources are disabled because they returned HTML instead of valid feeds at check time.

## Facts
- Status: ok, no error, duration 1394ms
- YAML config version 1, timezone America/Chicago, run_hour 7, output_dir ~/opportunities
- 5 enabled Reddit sources: lasercutting, CNC, signshop, cabinetry, woodworking
- 4 enabled web sources: hnrss laser cutter, hnrss CNC router, woodworkingnetwork RSS, lightburn blog Atom
- 2 disabled web sources: cnccookbook, sign-media (returned HTML instead of feed)
- Global settings: max_items_per_source 25, rate_limit_delay 2.5s, dedupe_window_days 30
- Topics section defines laser-cutting and cnc topics with keywords and skills arrays
- Validation command: python3 -m opportunity_scanner config.yaml

## Concepts
- YAML configuration file
- opportunity scanner
- RSS/Reddit source monitoring
- keyword filtering and dedupe window

## Files
- `config.yaml`
- `config.example.yaml`

_Importance: 5 · Confidence: 1_
