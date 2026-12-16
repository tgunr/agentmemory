---
type: CommandRun
title: Failed python script to inspect cron jobs
description: Attempted to parse and filter /Users/davec/.hermes/cron/jobs.json
resource: agentmemory://observation/obs_mxoxq746_da45a08aabfa
tags: ["JSON parsing error", "python AttributeError", "cron job management", "commandrun"]
timestamp: 2026-12-15T16:47:45.030699+00:00
source: agentmemory
session_id: local-ae716b70fc8def6bb0c0ef3f2def268a365d9d198423f2641cdf13c3ea6c519f
importance: 4
confidence: 1
---
# Summary

A python one-liner intended to filter and inspect specific cron jobs in jobs.json failed. The error indicates the JSON structure is likely a dictionary containing a string or the file content is not formatted as an array of objects as expected.

## Facts
- Command failed with AttributeError: 'str' object has no attribute 'get'
- The script expected jobs.json to contain a list of dictionaries, but encountered a string
- Target jobs: 'Morning briefing' and 'Important-mail monitor'

## Concepts
- JSON parsing error
- python AttributeError
- cron job management

## Files
- `/Users/davec/.hermes/cron/jobs.json`

_Importance: 4 · Confidence: 1_
