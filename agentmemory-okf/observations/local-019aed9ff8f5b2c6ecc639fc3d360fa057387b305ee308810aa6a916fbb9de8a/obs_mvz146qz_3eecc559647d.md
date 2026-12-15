---
type: FileRead
title: Read hermes-okf-mirror.sh
description: Examination of the nightly Hermes conversation export script
resource: agentmemory://observation/obs_mvz146qz_3eecc559647d
tags: ["bash scripting", "data archival", "SQLite export", "nightly cron job pattern", "fileread"]
timestamp: 2026-11-02T09:00:53.671820+00:00
source: agentmemory
session_id: local-019aed9ff8f5b2c6ecc639fc3d360fa057387b305ee308810aa6a916fbb9de8a
importance: 3
confidence: 1
---
# Summary

The user inspected a bash script designed to mirror Hermes conversation data into a flat markdown format for archival purposes. This script orchestrates a Python export utility, manages file counting/sizing, and handles dated backups.

## Facts
- Script purpose: Nightly export of Hermes conversations from SQLite to markdown files.
- Uses python3 script: /Users/davec/.hermes/scripts/hermes_conversation_export.py
- Output directory: /Users/davec/data/hermes-okf/bundle
- Includes automated archiving to .tar.gz and logging to mirror.log

## Concepts
- bash scripting
- data archival
- SQLite export
- nightly cron job pattern

## Files
- `/Users/davec/.hermes/scripts/hermes-okf-mirror.sh`

_Importance: 3 · Confidence: 1_
