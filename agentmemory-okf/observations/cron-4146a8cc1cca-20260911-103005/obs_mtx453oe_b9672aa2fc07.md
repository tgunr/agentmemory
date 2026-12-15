---
type: CommandRun
title: Himalaya envelope list command failed
description: Attempting to list envelopes via CLI
resource: agentmemory://observation/obs_mtx453oe_b9672aa2fc07
tags: ["CLI argument parsing", "himalaya CLI", "commandrun"]
timestamp: 2026-09-11T15:30:38.171581+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260911_103005
importance: 3
confidence: 1
---
# Summary

An attempt to list envelopes sorted by date failed because the CLI tool misidentified the 'date' argument as the value for the '--page-size' flag. This suggests a syntax error in the command usage or a change in the CLI argument parsing logic.

## Facts
- Command executed: himalaya envelope list --account default -s date -o json
- Error: invalid value 'date' for '--page-size <NUMBER>'
- The CLI interpreted the '-s' flag incorrectly or misparsed the arguments

## Concepts
- CLI argument parsing
- himalaya CLI

_Importance: 3 · Confidence: 1_
