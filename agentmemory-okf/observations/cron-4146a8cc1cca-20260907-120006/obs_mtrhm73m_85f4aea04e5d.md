---
type: CommandRun
title: Himalaya CLI command failure
description: Attempted to read envelope using unrecognized subcommand
resource: agentmemory://observation/obs_mtrhm73m_85f4aea04e5d
tags: ["CLI subcommand error", "himalaya CLI", "commandrun"]
timestamp: 2026-09-07T17:01:13.710313+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260907_120006
importance: 2
confidence: 1
---
# Summary

The attempt to read an envelope via the himalaya CLI failed because 'read' is not a valid subcommand for the envelope context. The CLI suggested using 'thread' instead.

## Facts
- Command executed: himalaya envelope read --account default 112100
- Error: unrecognized subcommand 'read'
- Suggested subcommand: 'thread'

## Concepts
- CLI subcommand error
- himalaya CLI

_Importance: 2 · Confidence: 1_
