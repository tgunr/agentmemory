---
type: CommandRun
title: Failed to show Himalaya message
description: Attempted to use unrecognized subcommand 'show' in himalaya CLI
resource: agentmemory://observation/obs_mto6o3tq_54d8928d652c
tags: ["CLI subcommand error", "himalaya CLI", "commandrun"]
timestamp: 2026-09-05T09:31:28.475279+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260905_043029
importance: 2
confidence: 1
---
# Summary

The attempt to retrieve a specific message using the 'show' subcommand failed because it is not a valid command for the himalaya CLI. The user needs to discover the correct subcommand for viewing messages.

## Facts
- Command executed: himalaya message show --account default id 112049
- CLI returned error: unrecognized subcommand 'show'
- The tool usage requires checking 'himalaya message --help' for correct syntax

## Concepts
- CLI subcommand error
- himalaya CLI

_Importance: 2 · Confidence: 1_
