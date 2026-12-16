---
type: CommandRun
title: Failed attempt to list Himalaya envelopes
description: Executing list command with incorrect flag value
resource: agentmemory://observation/obs_mtxmczan_c488c414c3d0
tags: ["CLI argument parsing", "himalaya CLI", "commandrun"]
timestamp: 2026-09-12T00:00:38.821772+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260911_190013
importance: 2
confidence: 1
---
# Summary

The attempt to list envelopes sorted by date failed because the 'himalaya' CLI interpreted the -s flag as --page-size, which expects a numeric value. This indicates a syntax error in the command arguments provided for the himalaya tool.

## Facts
- Command used: himalaya envelope list --account default -s date -o json
- Error: invalid value 'date' for '--page-size <NUMBER>'
- The flag -s was misinterpreted by the CLI as --page-size instead of a sort option

## Concepts
- CLI argument parsing
- himalaya CLI

_Importance: 2 · Confidence: 1_
