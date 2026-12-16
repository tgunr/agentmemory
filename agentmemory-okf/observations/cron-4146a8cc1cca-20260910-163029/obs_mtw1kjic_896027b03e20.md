---
type: CommandRun
title: Himalaya envelope list failed due to argument error
description: Attempting to list envelopes via himalaya CLI
resource: agentmemory://observation/obs_mtw1kjic_896027b03e20
tags: ["CLI argument parsing", "himalaya CLI", "commandrun"]
timestamp: 2026-09-10T21:30:53.503181+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260910_163029
importance: 3
confidence: 1
---
# Summary

An attempt to list envelopes using the himalaya CLI failed because the command parser incorrectly assigned the value 'date' to the '--page-size' flag. This indicates a syntax error in the command construction or a change in CLI argument handling.

## Facts
- Command: himalaya envelope list --account default -s date -o json -- after 2026-09-10
- Error: invalid value 'date' for '--page-size <NUMBER>'
- The CLI interpreted '-s date' incorrectly, likely due to argument parsing order or misinterpretation of flags

## Concepts
- CLI argument parsing
- himalaya CLI

_Importance: 3 · Confidence: 1_
