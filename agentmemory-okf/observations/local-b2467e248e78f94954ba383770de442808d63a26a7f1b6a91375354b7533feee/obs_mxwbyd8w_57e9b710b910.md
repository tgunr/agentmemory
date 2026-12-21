---
type: CommandRun
title: Explored ~/.hermes/cron directory and scratch state files
description: Listed lock files, job backups, inbox-related outputs, and scratch state
resource: agentmemory://observation/obs_mxwbyd8w_57e9b710b910
tags: ["cron job state files", "~/.hermes/cron directory structure", "scratch state files", "commandrun"]
timestamp: 2026-12-20T21:00:24.080392+00:00
source: agentmemory
session_id: local-b2467e248e78f94954ba383770de442808d63a26a7f1b6a91375354b7533feee
importance: 4
confidence: 1
---
# Summary

A terminal command explored the Hermes cron directory structure, revealing lock files, job configuration backups (including disabled kilo-models and mail variants), dated inbox output markdown files, and scratch state files including a prune marker and a voice categorization log. This establishes the layout of cron-managed job state and output artifacts.

## Facts
- Command: ls -la ~/.hermes/cron/ 2>/dev/null | head -20; grep -rl "inbox" ~/.hermes/cron/ 2>/dev/null | head; ls -la ~/.hermes/cache/scratch/ 2>/dev/null | head -20
- Exit code 0, no error, duration 462ms
- ~/.hermes/cron/ contains .fire-*.lock files dated Aug 2026 to Dec 17 2026
- Backup job files found: jobs.json.bak-20261215-okfworkdir, jobs.json.bak-disable-kilo-models, jobs.json.bak-disable-mail
- Files matching "inbox" are dated markdown outputs under ~/.hermes/cron/output/a9b330e497a5/ from Nov-Dec 2026
- Scratch directory ~/.hermes/cache/scratch/ contains .last_prune (0 bytes, Dec 20 14:11) and categorize-voice.log (3307 bytes, Dec 20 11:05)

## Concepts
- cron job state files
- ~/.hermes/cron directory structure
- scratch state files

## Files
- `/Users/davec/.hermes/cron/jobs.json.bak-20261215-okfworkdir`
- `/Users/davec/.hermes/cron/jobs.json.bak-disable-kilo-models`
- `/Users/davec/.hermes/cron/jobs.json.bak-disable-mail`
- `/Users/davec/.hermes/cron/output/a9b330e497a5/2026-12-20_08-01-02.md`
- `/Users/davec/.hermes/cache/scratch/.last_prune`
- `/Users/davec/.hermes/cache/scratch/categorize-voice.log`

_Importance: 4 · Confidence: 1_
