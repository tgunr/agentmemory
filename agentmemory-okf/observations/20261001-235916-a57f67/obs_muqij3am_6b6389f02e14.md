---
type: CommandRun
title: Counted usable Hermes session request dumps
description: Ran Python inspection of ~/.hermes/sessions dumps
resource: agentmemory://observation/obs_muqij3am_6b6389f02e14
tags: ["Python script execution", "session dump inspection", "JSON file parsing", "~/.hermes/sessions", "commandrun"]
timestamp: 2026-10-02T05:18:44.587286+00:00
source: agentmemory
session_id: 20261001_235916_a57f67
importance: 3
confidence: 1
---
# Summary

A terminal command executed a Python script that scanned the Hermes session dump directory, filtered out cron-related dumps, selected the 40 most recent request dumps, and confirmed all 40 were valid JSON with readable request bodies. This verifies session dump availability without modifying any files.

## Facts
- Command searched ~/.hermes/sessions/request_dump_*.json files
- Excluded dump files with '_cron_' in their basename
- Sorted matched files by modification time, newest first
- Attempted to load the request body from the top 40 dumps
- All 40 dump files were successfully loaded (used 40)
- Exit code was 0, no errors reported

## Concepts
- Python script execution
- session dump inspection
- JSON file parsing
- ~/.hermes/sessions

## Files
- `~/.hermes/sessions/request_dump_*.json`

_Importance: 3 · Confidence: 1_
