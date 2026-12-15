---
type: CommandRun
title: Attempted to list Himalaya envelopes
description: Running 'himalaya envelope list' via terminal
resource: agentmemory://observation/obs_mtd2wmpc_1f27ab07c413
tags: ["CLI error handling", "himalaya", "backend configuration", "commandrun"]
timestamp: 2026-08-28T15:00:39.790016+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260828_100004
importance: 3
confidence: 1
---
# Summary

The user attempted to list envelopes using the Himalaya CLI tool. The command failed because the feature is either unavailable or missing necessary backend configuration.

## Facts
- Command 'himalaya envelope list' failed with an error
- Error message: 'cannot list envelopes: feature not available, or backend configuration for this functionality is not set'
- The exit code returned was 0 despite the error message being printed to stderr

## Concepts
- CLI error handling
- himalaya
- backend configuration

_Importance: 3 · Confidence: 1_
