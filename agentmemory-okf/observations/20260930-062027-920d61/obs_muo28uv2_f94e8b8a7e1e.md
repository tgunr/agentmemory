---
type: CommandRun
title: LongCat model config checked; cron jobs unaffected
description: Verified model IDs in Hermes config and cron job definitions
resource: agentmemory://observation/obs_muo28uv2_f94e8b8a7e1e
tags: ["LongCat model", "Hermes configuration", "cron jobs", "preset free-mix", "model ID grep", "commandrun"]
timestamp: 2026-09-30T12:07:20.891856+00:00
source: agentmemory
session_id: 20260930_062027_920d61
importance: 2
confidence: 1
---
# Summary

Inspected the Hermes configuration and cron jobs for references to longcat-2.0. The model ID appears in two config locations, while cron relies on a preset name, confirming no cron change is required.

## Facts
- ~/.hermes/config.yaml contains model meituan/longcat-2.0:free on lines 11 and 54.
- Grep of ~/.hermes/cron/jobs.json for longcat-2.0 returned no matching lines.
- Cron jobs use preset name free-mix rather than model IDs, so no cron edit is needed.

## Concepts
- LongCat model
- Hermes configuration
- cron jobs
- preset free-mix
- model ID grep

## Files
- `~/.hermes/config.yaml`
- `~/.hermes/cron/jobs.json`

_Importance: 2 · Confidence: 1_
