---
type: CommandRun
title: Failed Himalaya envelope list command
description: Attempted to list envelopes for a specific date via terminal
resource: agentmemory://observation/obs_mxo340iw_949660dbbe0d
tags: ["CLI argument error", "himalaya cli", "commandrun"]
timestamp: 2026-12-15T02:30:41.576286+00:00
source: agentmemory
session_id: local-bed1688028f232f10b01eae46db8f7cc489b398590092dceaa6598c5d458cbad
importance: 3
confidence: 1
---
# Summary

The user tried to list Himalaya envelopes for a specific date, but the syntax used for the date argument was incorrect, causing the CLI to reject the input. This suggests the command structure for filtering by date in the Himalaya CLI needs verification via --help.

## Facts
- Command attempted: himalaya envelope list --account default --page-size 30 "date 2026-12-14"
- The command failed due to an unexpected argument: 'date 2026-12-14'
- Exit code was 0 despite the error message from the CLI tool

## Concepts
- CLI argument error
- himalaya cli

_Importance: 3 · Confidence: 1_
