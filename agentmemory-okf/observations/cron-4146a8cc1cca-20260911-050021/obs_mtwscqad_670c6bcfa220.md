---
type: CommandRun
title: Failed Himalaya envelope listing
description: Attempted to list envelopes sorted by date via terminal
resource: agentmemory://observation/obs_mtwscqad_670c6bcfa220
tags: ["CLI argument parsing", "himalaya CLI", "commandrun"]
timestamp: 2026-09-11T10:00:38.674959+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260911_050021
importance: 3
confidence: 1
---
# Summary

An attempt to list envelopes using the himalaya CLI failed because the '-s' flag was incorrectly parsed as the '--page-size' argument. This indicates a potential argument order issue or a misunderstanding of the CLI's flag syntax.

## Facts
- Command used: himalaya envelope list --account default -s date -o json
- Error message: invalid value 'date' for '--page-size <NUMBER>'
- The CLI misinterpreted the '-s date' flag as a value for the '--page-size' option

## Concepts
- CLI argument parsing
- himalaya CLI

_Importance: 3 · Confidence: 1_
