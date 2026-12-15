---
type: CommandRun
title: Failed Himalaya envelope list command
description: Attempting to list envelopes sorted by date
resource: agentmemory://observation/obs_mtz0r1w1_f0ae439aa8e1
tags: ["CLI argument parsing", "himalaya CLI", "commandrun"]
timestamp: 2026-09-12T23:31:16.163123+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260912_183043
importance: 2
confidence: 1
---
# Summary

The user attempted to list envelopes using the himalaya CLI sorted by date. The command failed because the argument parsing incorrectly associated 'date' with the page-size parameter.

## Facts
- Command used: himalaya envelope list --account default -s date
- Error: invalid value 'date' for '--page-size <NUMBER>'
- The CLI interpreted the '-s' flag (intended for sort) as '-s' for page-size, or misparsed the arguments

## Concepts
- CLI argument parsing
- himalaya CLI

_Importance: 2 · Confidence: 1_
