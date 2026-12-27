---
type: file_write
title: Write opp-demo config.yaml
description: Configuration for opportunity demo pipeline
resource: agentmemory://observation/obs_mxw36ahb_c2faf419aa6a
tags: ["YAML configuration", "RSS feed source", "topic keyword matching", "dedupe window", "file_write"]
timestamp: 2026-12-20T16:54:37.199437+00:00
source: agentmemory
session_id: local-65caae594be4f335607465b9bcd81e42fc2acf25557cce807a49bf214d467f3b
importance: 4
confidence: 1
---
# Summary

Created the opp-demo configuration file defining pipeline schedule, rate limits, dedup window, enabled/disabled sources, and topic keyword/skill mappings. The config includes one intentionally dead source and one disabled Reddit source for testing.

## Facts
- Wrote /home/davec/.hermes/cache/scratch/opp-demo/config.yaml (912 bytes)
- Timezone America/Chicago, run_hour 7, output_dir /home/davec/.hermes/cache/scratch/opp-demo-out
- max_items_per_source 5, rate_limit_delay_seconds 0.5, dedupe_window_days 30
- Sources: web-hn-rss (HN frontpage RSS), web-example (example.com), web-dead (localhost:9, dead), reddit-lasercutting (disabled)
- Topics: laser-cutting, cnc, sign-making, cabinetry, automation with keywords and skills
- Lint status ok, directories created, write verified

## Concepts
- YAML configuration
- RSS feed source
- topic keyword matching
- dedupe window

## Files
- `/home/davec/.hermes/cache/scratch/opp-demo/config.yaml`

_Importance: 4 · Confidence: 1_
