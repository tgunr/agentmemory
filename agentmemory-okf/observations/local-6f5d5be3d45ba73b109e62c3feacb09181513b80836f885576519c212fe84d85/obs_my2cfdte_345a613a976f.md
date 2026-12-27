---
type: CommandRun
title: Listed Hermes cron directory and searched for inbox references
description: Terminal command listing ~/.hermes/cron and grepping for "inbox"
resource: agentmemory://observation/obs_my2cfdte_345a613a976f
tags: ["cron job scheduling", "Hermes cron directory", "inbox processing", "commandrun"]
timestamp: 2026-12-25T02:00:15.026406+00:00
source: agentmemory
session_id: local-6f5d5be3d45ba73b109e62c3feacb09181513b80836f885576519c212fe84d85
importance: 4
confidence: 1
---
# Summary

A terminal command listed the contents of the Hermes cron directory and searched for files containing "inbox". The directory contains numerous lock files and backup job configuration files. Several output markdown files and backup jobs.json files reference "inbox", suggesting cron jobs related to inbox processing exist or existed in this system.

## Facts
- Command executed: ls -la ~/.hermes/cron 2>/dev/null | head -20; echo "---"; grep -rl "inbox" ~/.hermes/cron 2>/dev/null | head
- Directory ~/.hermes/cron contains 44 entries including many .fire-*.lock files dated from Aug to Dec 2026
- Exit code was 0, command completed successfully in 335ms
- Files containing "inbox": jobs.json.bak-20261215-okfworkdir, jobs.json.bak-disable-kilo-models, jobs.json.bak-disable-mail, and multiple output .md files under /Users/davec/.hermes/cron/output/a9b330e497a5/

## Concepts
- cron job scheduling
- Hermes cron directory
- inbox processing

## Files
- `/Users/davec/.hermes/cron`
- `/Users/davec/.hermes/cron/jobs.json.bak-20261215-okfworkdir`
- `/Users/davec/.hermes/cron/jobs.json.bak-disable-kilo-models`
- `/Users/davec/.hermes/cron/jobs.json.bak-disable-mail`
- `/Users/davec/.hermes/cron/output/a9b330e497a5/2026-12-22_08-00-47.md`
- `/Users/davec/.hermes/cron/output/a9b330e497a5/2026-12-17_08-02-51.md`
- `/Users/davec/.hermes/cron/output/a9b330e497a5/2026-11-29_08-01-11.md`
- `/Users/davec/.hermes/cron/output/a9b330e497a5/2026-12-19_08-01-43.md`
- `/Users/davec/.hermes/cron/output/a9b330e497a5/2026-12-04_08-01-29.md`
- `/Users/davec/.hermes/cron/output/a9b330e497a5/2026-12-20_08-01-02.md`
- `/Users/davec/.hermes/cron/output/a9b330e497a5/2026-12-14_12-53-54.md`

_Importance: 4 · Confidence: 1_
