---
type: CommandRun
title: Himalaya message subcommand error
description: Attempted to use 'show' subcommand with himalaya CLI
resource: agentmemory://observation/obs_mtrwmcu6_ed0d113322d4
tags: ["CLI error", "himalaya cli", "commandrun"]
timestamp: 2026-09-08T00:01:15.374401+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260907_190013
importance: 2
confidence: 1
---
# Summary

An attempt was made to retrieve messages using an invalid 'show' subcommand. The tool returned an error indicating that 'show' is not a valid subcommand for 'himalaya message'.

## Facts
- Command executed: himalaya message show --account default 112095
- The 'show' subcommand is unrecognized by the himalaya CLI
- CLI suggests using 'himalaya message --help' for correct usage

## Concepts
- CLI error
- himalaya cli

_Importance: 2 · Confidence: 1_
