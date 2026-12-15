---
type: CommandRun
title: Failed himalaya envelope list command
description: Attempted to list envelopes via himalaya CLI
resource: agentmemory://observation/obs_mtu4zmay_047328f8823a
tags: ["CLI argument parsing", "himalaya CLI", "envelope management", "commandrun"]
timestamp: 2026-09-09T13:31:03.463490+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260909_083047
importance: 3
confidence: 1
---
# Summary

An attempt to list envelopes sorted by date failed because the himalaya CLI misidentified the 'date' argument as a numeric page-size value. This indicates a potential argument parsing issue or incorrect flag usage for the version of himalaya installed.

## Facts
- Command used: himalaya envelope list --account default -s date -o json
- Error: invalid value 'date' for '--page-size <NUMBER>'
- The CLI interpreted the '-s' (sort) flag as '-p' (page-size) or misparsed the arguments

## Concepts
- CLI argument parsing
- himalaya CLI
- envelope management

_Importance: 3 · Confidence: 1_
