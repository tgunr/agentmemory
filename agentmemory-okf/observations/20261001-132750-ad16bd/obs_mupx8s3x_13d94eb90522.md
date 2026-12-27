---
type: discovery
title: Hermes develop profile filesystem inspection
description: Checked skills directory and cron state under ~/.hermes/profiles/develop
resource: agentmemory://observation/obs_mupx8s3x_13d94eb90522
tags: ["Hermes profile", "skills directory", "cron scheduler", "discovery"]
timestamp: 2026-10-01T19:22:51.595170+00:00
source: agentmemory
session_id: 20261001_132750_ad16bd
importance: 3
confidence: 1
---
# Summary

Inspected the develop profile's skills and cron directories. Skills directory is a real folder (not symlinked), with only dogfood populated by a SKILL.md while hardware and image-processing are empty. Cron has no jobs.json defined but the ticker is running with recent heartbeat and last-success timestamps.

## Facts
- skills is a real directory, not a symlink, at /Users/davec/.hermes/profiles/develop/skills
- skills/dogfood contains SKILL.md; skills/hardware and skills/image-processing are empty
- cron/ has no jobs.json; contains executions.db, output/, .jobs.lock, .tick.lock, ticker_heartbeat, ticker_last_success
- ticker_last_success and ticker_heartbeat both updated Oct 1 14:22

## Concepts
- Hermes profile
- skills directory
- cron scheduler

## Files
- `/Users/davec/.hermes/profiles/develop/skills`
- `/Users/davec/.hermes/profiles/develop/cron`

_Importance: 3 · Confidence: 1_
