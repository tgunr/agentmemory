---
type: CommandRun
title: Attempted to list Himalaya envelopes
description: Testing functionality of himalaya CLI
resource: agentmemory://observation/obs_mtczok91_5e12a99b0f7c
tags: ["CLI configuration", "himalaya envelope", "backend configuration", "commandrun"]
timestamp: 2026-08-28T13:30:24.514737+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260828_083000
importance: 3
confidence: 1
---
# Summary

The user attempted to list envelopes using the Himalaya CLI to check status. The command failed because the feature is unavailable or the backend is not configured, suggesting a configuration issue or limited CLI capabilities.

## Facts
- Command: himalaya envelope list --page-size 5
- Error: cannot list envelopes: feature not available, or backend configuration for this functionality is not set
- Exit code: 0 (despite the error message being returned in stdout/stderr)

## Concepts
- CLI configuration
- himalaya envelope
- backend configuration

_Importance: 3 · Confidence: 1_
