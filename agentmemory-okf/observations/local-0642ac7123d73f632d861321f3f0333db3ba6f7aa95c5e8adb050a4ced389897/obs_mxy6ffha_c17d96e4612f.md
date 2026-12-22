---
type: CommandRun
title: SQLite email index query showing recent messages
description: Terminal command querying envidx.sqlite for emails since 2026-12-19, filtered and truncated to 60 rows
resource: agentmemory://observation/obs_mxy6ffha_c17d96e4612f
tags: ["SQLite email indexing", "envidx.sqlite", "Proxmox syncoid-runner cron jobs", "Hermes Agent email monitoring", "commandrun"]
timestamp: 2026-12-22T04:01:14.782528+00:00
source: agentmemory
session_id: local-0642ac7123d73f632d861321f3f0333db3ba6f7aa95c5e8adb050a4ced389897
importance: 4
confidence: 1
---
# Summary

A terminal command queried the Hermes email index SQLite database to list recent messages after a cutoff timestamp, excluding common newsletters and services via grep. The output displays sender, timestamp, and subject for approximately 60 emails, dominated by Hermes Agent self-messages and Proxmox ZFS replication cron jobs from syncoid-runner.

## Facts
- Tool: terminal, task_id: cron:4146a8cc1cca:c9979828e46547079e747539d456ca59, duration: 118ms, status: ok
- Database: /Users/davec/.hermes/cache/scratch/envidx.sqlite
- Query selects datetime, sender address, and subject substring for messages received after 2026-12-19 18:00:00 UTC
- Output includes Hermes Agent emails, Proxmox cron syncoid-runner jobs, and various commercial/personal emails
- Email dates in output show year 2057 (e.g., 2057-12-21) due to epoch offset handling
- Result truncated at 60 rows via head -60

## Concepts
- SQLite email indexing
- envidx.sqlite
- Proxmox syncoid-runner cron jobs
- Hermes Agent email monitoring

## Files
- `/Users/davec/.hermes/cache/scratch/envidx.sqlite`

_Importance: 4 · Confidence: 1_
