---
type: CommandRun
title: Failed himalaya message show command
description: Attempted to retrieve messages via himalaya CLI
resource: agentmemory://observation/obs_mtrwm4ej_d1344cef70c8
tags: ["CLI usage", "himalaya CLI", "commandrun"]
timestamp: 2026-09-08T00:01:04.449637+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260907_190013
importance: 2
confidence: 1
---
# Summary

The user attempted to display messages using an incorrect subcommand 'show'. The CLI returned a usage error indicating that 'show' is not a valid subcommand for 'himalaya message'.

## Facts
- Command 'himalaya message show --account default 112108' failed
- Error: unrecognized subcommand 'show'
- The himalaya CLI expects a different subcommand for the message module

## Concepts
- CLI usage
- himalaya CLI

_Importance: 2 · Confidence: 1_
