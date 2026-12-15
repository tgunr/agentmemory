---
type: CommandRun
title: Check himalaya installation and list envelopes
description: Verifying himalaya CLI presence and folder accessibility
resource: agentmemory://observation/obs_mtcxjl0f_142acdedb31b
tags: ["himalaya CLI", "email backend configuration", "envelope listing", "commandrun"]
timestamp: 2026-08-28T12:30:32.987254+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260828_073008
importance: 5
confidence: 1
---
# Summary

The attempt to list email envelopes in the INBOX folder via the himalaya CLI failed due to missing backend configuration or an unavailable feature. This suggests that while the tool is installed, its configuration for email backend access is incomplete.

## Facts
- himalaya is installed at /opt/homebrew/bin/himalaya
- Command 'himalaya envelope list --folder INBOX' failed
- Error: 'cannot list envelopes: feature not available, or backend configuration for this functionality is not set'
- Exit code was 0 despite the tool error

## Concepts
- himalaya CLI
- email backend configuration
- envelope listing

_Importance: 5 · Confidence: 1_
