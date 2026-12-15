---
type: CommandRun
title: Failed himalaya envelope list command
description: Attempting to list envelopes using himalaya CLI
resource: agentmemory://observation/obs_mtyc2mjj_5fc361f28e3c
tags: ["CLI argument parsing", "himalaya CLI", "commandrun"]
timestamp: 2026-09-12T12:00:25.753949+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260912_070010
importance: 3
confidence: 1
---
# Summary

An attempt to list envelopes sorted by date via the himalaya CLI failed because the tool incorrectly parsed the '-s' flag as '--page-size'. This indicates a mismatch between the intended command syntax and the CLI's argument parser.

## Facts
- Command used: himalaya envelope list --account default -s date -o json
- Error: invalid value 'date' for '--page-size <NUMBER>'
- The flag '-s' is being misinterpreted by the CLI as '--page-size' instead of a sorting parameter

## Concepts
- CLI argument parsing
- himalaya CLI

_Importance: 3 · Confidence: 1_
