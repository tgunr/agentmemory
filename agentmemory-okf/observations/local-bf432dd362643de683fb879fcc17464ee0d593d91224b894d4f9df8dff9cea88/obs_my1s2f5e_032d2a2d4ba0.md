---
type: Search
title: Search cron directory for "inbox" references
description: Explored ~/.hermes/cron for inbox-related cron jobs and outputs
resource: agentmemory://observation/obs_my1s2f5e_032d2a2d4ba0
tags: ["cron jobs", "inbox search", "search"]
timestamp: 2026-12-24T16:30:17.906325+00:00
source: agentmemory
session_id: local-bf432dd362643de683fb879fcc17464ee0d593d91224b894d4f9df8dff9cea88
importance: 2
confidence: 1
---
# Summary

Explored the Hermes cron directory to locate inbox-related jobs and outputs. The search found "inbox" references in several backup jobs.json files and historical output markdown files under the a9b330e497a5 job output directory.

## Facts
- ~/.hermes/cron contains many .fire-*.lock files from cron job runs
- grep -rl "inbox" found matches in jobs.json.bak-20261215-okfworkdir, jobs.json.bak-disable-kilo-models, and jobs.json.bak-disable-mail
- Output markdown files under ~/.hermes/cron/output/a9b330e497a5/ contain "inbox" references (dates 2026-11-29 through 2026-12-22)

## Concepts
- cron jobs
- inbox search

## Files
- `~/.hermes/cron/jobs.json.bak-20261215-okfworkdir`
- `~/.hermes/cron/jobs.json.bak-disable-kilo-models`
- `~/.hermes/cron/jobs.json.bak-disable-mail`

_Importance: 2 · Confidence: 1_
