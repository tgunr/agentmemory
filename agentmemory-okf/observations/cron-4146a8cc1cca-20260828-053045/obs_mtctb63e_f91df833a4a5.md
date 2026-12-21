---
type: CommandRun
title: himalaya envelope list fails - backend not configured
description: Terminal command listing INBOX envelopes returned configuration error
resource: agentmemory://observation/obs_mtctb63e_f91df833a4a5
tags: ["himalaya email client", "envelope list", "backend configuration", "commandrun"]
timestamp: 2026-08-28T10:32:01.943315+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260828_053045
importance: 3
confidence: 1
---
# Summary

Attempted to list email envelopes from the INBOX folder using himalaya with a page size of 10. The command failed because the required backend functionality is not configured or available. No envelope data was retrieved.

## Facts
- Command executed: himalaya envelope list --folder INBOX --page-size 10
- Error message: cannot list envelopes: feature not available, or backend configuration for this functionality is not set
- Exit code: 1
- Suggested troubleshooting: run with --debug for spantrace logs or --trace for verbose backtrace logs

## Concepts
- himalaya email client
- envelope list
- backend configuration

_Importance: 3 · Confidence: 1_
