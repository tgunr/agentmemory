---
type: CommandRun
title: Failed Himalaya envelope listing
description: Attempted to list envelopes sorted by date and description
resource: agentmemory://observation/obs_mtynw5pn_65fc50a38719
tags: ["CLI argument parsing", "himalaya CLI", "commandrun"]
timestamp: 2026-09-12T17:31:19.396146+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260912_123053
importance: 3
confidence: 1
---
# Summary

The user attempted to list Himalaya envelopes sorted by date and description, but the command failed because the CLI tool misparsed the '-s' flag as '--page-size'. This indicates either a CLI syntax error or a bug in how the 'himalaya' tool processes arguments.

## Facts
- Command used: himalaya envelope list --account default -s date,desc
- Error: invalid value 'date,desc' for '--page-size <NUMBER>'
- The CLI incorrectly interpreted the sort flag '-s' as the page-size flag

## Concepts
- CLI argument parsing
- himalaya CLI

_Importance: 3 · Confidence: 1_
