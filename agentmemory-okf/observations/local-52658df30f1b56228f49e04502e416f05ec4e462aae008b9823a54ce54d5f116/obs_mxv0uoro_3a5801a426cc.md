---
type: CommandRun
title: Hermes cron job inspection script failed with AttributeError
description: Terminal command reading /home/davec/.hermes/cron/jobs.json
resource: agentmemory://observation/obs_mxv0uoro_3a5801a426cc
tags: ["cron jobs", "Hermes", "JSON parsing", "Python AttributeError", "task scheduler", "commandrun"]
timestamp: 2026-12-19T23:01:50.436552+00:00
source: agentmemory
session_id: local-52658df30f1b56228f49e04502e416f05ec4e462aae008b9823a54ce54d5f116
importance: 4
confidence: 1
---
# Summary

A terminal command ran a Python script to inspect Hermes cron jobs stored in /home/davec/.hermes/cron/jobs.json. The script failed because the JSON structure contained strings at the level where it expected dictionaries, causing .get() to fail on a str object. This indicates the cron jobs file structure differs from what the inspection script assumed.

## Facts
- Python one-liner attempted to load /home/davec/.hermes/cron/jobs.json and filter jobs by name containing 'wind-down' or 'Morning briefing'
- Command failed with AttributeError: 'str' object has no attribute 'get' at line 4 of stdin script
- Exit code 1, duration 487ms, tool call ID call_27e41732d866
- Task ID: cron:579965e2d62f:51da55c9d1694490876af2e6a2e84bbb
- Script intended to print job id, name, prompt, deliver, and schedule fields

## Concepts
- cron jobs
- Hermes
- JSON parsing
- Python AttributeError
- task scheduler

## Files
- `/home/davec/.hermes/cron/jobs.json`

_Importance: 4 · Confidence: 1_
