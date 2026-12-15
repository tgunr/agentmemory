---
type: CommandRun
title: Himalaya IMAP connectivity test
description: Testing envelope and folder listing via himalaya CLI
resource: agentmemory://observation/obs_mtcr6so3_5be9f001d8fd
tags: ["IMAP", "CLI connectivity testing", "himalaya", "commandrun"]
timestamp: 2026-08-28T09:32:38.688645+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260828_043040
importance: 5
confidence: 1
---
# Summary

The user attempted to verify IMAP functionality using the himalaya CLI tool. Both envelope and folder listing commands failed, indicating that either the backend configuration is missing or the specific IMAP features are not supported by the current setup.

## Facts
- himalaya envelope list failed with error: feature not available
- himalaya folder list failed with error: feature not available
- Exit codes were 0 despite the error messages

## Concepts
- IMAP
- CLI connectivity testing
- himalaya

_Importance: 5 · Confidence: 1_
