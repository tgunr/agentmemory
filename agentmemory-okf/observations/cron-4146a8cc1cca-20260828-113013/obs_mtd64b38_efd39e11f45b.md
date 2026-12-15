---
type: CommandRun
title: List Himalaya envelopes
description: Attempted to list envelopes via himalaya CLI
resource: agentmemory://observation/obs_mtd64b38_efd39e11f45b
tags: ["CLI configuration", "backend configuration", "himalaya CLI", "commandrun"]
timestamp: 2026-08-28T16:30:36.833099+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260828_113013
importance: 3
confidence: 1
---
# Summary

The attempt to list envelopes using the himalaya CLI failed because the feature is either unavailable or requires additional backend configuration. This indicates a potential setup issue with the himalaya tool or account configuration.

## Facts
- Command: himalaya envelope list --account default
- Error: feature not available or backend configuration missing
- Exit code: 0 (command executed but returned error message in stdout)

## Concepts
- CLI configuration
- backend configuration
- himalaya CLI

_Importance: 3 · Confidence: 1_
