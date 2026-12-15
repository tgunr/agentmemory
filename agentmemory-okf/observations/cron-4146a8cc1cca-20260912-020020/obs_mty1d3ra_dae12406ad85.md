---
type: CommandRun
title: Failed Himalaya envelope list command
description: Attempted to list envelopes sorted by date using CLI
resource: agentmemory://observation/obs_mty1d3ra_dae12406ad85
tags: ["CLI argument parsing", "himalaya CLI", "command line error", "commandrun"]
timestamp: 2026-09-12T07:00:38.852352+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260912_020020
importance: 3
confidence: 1
---
# Summary

An attempt to list envelopes sorted by date failed because the 'himalaya' CLI tool misinterpreted the '-s' flag as a numeric page-size argument. This indicates a syntax error in the command usage or a change in the CLI argument parsing logic.

## Facts
- Command used: himalaya envelope list --account default -s date -o json
- Error: invalid value 'date' for '--page-size <NUMBER>'
- The CLI tool misinterprets the '-s' (sort) flag as the '-p' (page-size) flag or positional argument

## Concepts
- CLI argument parsing
- himalaya CLI
- command line error

_Importance: 3 · Confidence: 1_
