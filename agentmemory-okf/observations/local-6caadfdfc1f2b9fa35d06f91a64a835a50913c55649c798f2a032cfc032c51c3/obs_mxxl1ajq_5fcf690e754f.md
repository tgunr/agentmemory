---
type: CommandRun
title: Listed ~/.hermes/cron directory and searched for inbox references
description: Terminal command listing cron dir contents and grep for "inbox"
resource: agentmemory://observation/obs_mxxl1ajq_5fcf690e754f
tags: ["cron job storage", "lock files", "inbox", "hermes", "commandrun"]
timestamp: 2026-12-21T18:02:23.270810+00:00
source: agentmemory
session_id: local-6caadfdfc1f2b9fa35d06f91a64a835a50913c55649c798f2a032cfc032c51c3
importance: 3
confidence: 1
---
# Summary

A terminal command explored the ~/.hermes/cron directory structure, listing lock files and searching for files containing "inbox". The directory holds numerous zero-byte .fire-*.lock files and several jobs.json backup files plus dated output markdown files that reference inbox. This appears to be reconnaissance of the Hermes cron job storage layout.

## Facts
- Command: ls -la ~/.hermes/cron 2>/dev/null | head -20; grep -rl "inbox" ~/.hermes/cron 2>/dev/null | head
- Exit code: 0, status: ok, duration: 296ms
- Directory contains multiple .fire-*.lock files (0 bytes each) dated Aug-Dec 2026
- Files matching "inbox": jobs.json.bak-20261215-okfworkdir, jobs.json.bak-disable-kilo-models, jobs.json.bak-disable-mail
- Output markdown files under /Users/davec/.hermes/cron/output/a9b330e497a5/ also contain "inbox"
- User is davec on macOS, path /Users/davec/.hermes/cron

## Concepts
- cron job storage
- lock files
- inbox
- hermes

## Files
- `/Users/davec/.hermes/cron`
- `/Users/davec/.hermes/cron/jobs.json.bak-20261215-okfworkdir`
- `/Users/davec/.hermes/cron/jobs.json.bak-disable-kilo-models`
- `/Users/davec/.hermes/cron/jobs.json.bak-disable-mail`
- `/Users/davec/.hermes/cron/output/a9b330e497a5/`

_Importance: 3 · Confidence: 1_
