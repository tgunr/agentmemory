---
type: CommandRun
title: Himalaya envelope list failed due unexpected 'date' argument
description: Scheduled email check command
resource: agentmemory://observation/obs_my1s2fcz_d396e52a1af8
tags: ["himalaya CLI", "email envelope listing", "command syntax", "commandrun"]
timestamp: 2026-12-24T16:30:18.179766+00:00
source: agentmemory
session_id: local-bf432dd362643de683fb879fcc17464ee0d593d91224b894d4f9df8dff9cea88
importance: 2
confidence: 1
---
# Summary

A scheduled email check used an invalid positional 'date' argument with himalaya, so envelope listing did not run. The command needs the correct option-based filter syntax instead.

## Facts
- Command was /opt/homebrew/bin/himalaya envelope list --account default date 2026-12-24 -s 60
- CLI returned: error: unexpected argument 'date' found
- Usage shown: himalaya envelope list [OPTIONS]
- Reported exit code was 0 despite the CLI usage error

## Concepts
- himalaya CLI
- email envelope listing
- command syntax

_Importance: 2 · Confidence: 1_
