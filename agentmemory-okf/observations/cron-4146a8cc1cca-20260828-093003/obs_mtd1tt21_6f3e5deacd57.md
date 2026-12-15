---
type: CommandRun
title: Attempted to list Himalaya envelopes
description: Running himalaya envelope list command
resource: agentmemory://observation/obs_mtd1tt21_6f3e5deacd57
tags: ["CLI error", "backend configuration", "himalaya", "envelope listing", "commandrun"]
timestamp: 2026-08-28T14:30:28.437449+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260828_093003
importance: 3
confidence: 1
---
# Summary

The user attempted to list email envelopes using the Himalaya CLI, but the command failed. The error suggests that the current backend configuration does not support the envelope listing feature.

## Facts
- Command used: himalaya envelope list --account default --folder INBOX
- Error encountered: cannot list envelopes: feature not available, or backend configuration for this functionality is not set
- Exit code: 1

## Concepts
- CLI error
- backend configuration
- himalaya
- envelope listing

_Importance: 3 · Confidence: 1_
