---
type: CommandRun
title: Himalaya envelope list failure
description: Attempting to list envelopes after a specific date
resource: agentmemory://observation/obs_mtbkc4mt_a0b4cd02fdc0
tags: ["himalaya cli", "envelope management", "backend configuration", "commandrun"]
timestamp: 2026-08-27T13:33:03.987263+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260827_083047
importance: 5
confidence: 1
---
# Summary

An attempt was made to retrieve Himalaya envelopes created after 2026-08-20. The command failed because the backend configuration for listing envelopes is either missing or the feature is unsupported in the current environment.

## Facts
- Command: himalaya envelope list "after 2026-08-20"
- Error: cannot list envelopes: feature not available, or backend configuration for this functionality is not set
- Exit code: 1

## Concepts
- himalaya cli
- envelope management
- backend configuration

_Importance: 5 · Confidence: 1_
