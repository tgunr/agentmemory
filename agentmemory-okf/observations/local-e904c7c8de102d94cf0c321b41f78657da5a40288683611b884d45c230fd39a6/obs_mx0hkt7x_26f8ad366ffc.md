---
type: CommandRun
title: Terminal command failed: himalaya envelope list
description: Attempting to list envelopes via himalaya CLI
resource: agentmemory://observation/obs_mx0hkt7x_26f8ad366ffc
tags: ["CLI configuration", "backend configuration", "himalaya CLI", "commandrun"]
timestamp: 2026-11-28T14:09:11.661635+00:00
source: agentmemory
session_id: local-e904c7c8de102d94cf0c321b41f78657da5a40288683611b884d45c230fd39a6
importance: 4
confidence: 1
---
# Summary

The attempt to list envelopes using the himalaya CLI failed because the automatic backend detection could not find a valid configuration for the 'default' account. This prevents access to envelope data via the terminal.

## Facts
- Command executed: himalaya envelope list --account default --page-size 30 --max-width 180
- Error message: No backend matching `auto` is configured for this account
- Exit code: 1

## Concepts
- CLI configuration
- backend configuration
- himalaya CLI

_Importance: 4 · Confidence: 1_
