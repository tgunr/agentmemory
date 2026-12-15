---
type: CommandRun
title: Test himalaya envelope listing
description: Attempting to list envelopes in the INBOX folder via CLI
resource: agentmemory://observation/obs_mtd9c0os_4434ccb06f96
tags: ["himalaya CLI", "envelope listing", "backend configuration", "commandrun"]
timestamp: 2026-08-28T18:00:35.448775+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260828_130019
importance: 5
confidence: 1
---
# Summary

Attempted to verify if the himalaya tool can list envelopes in the INBOX. The operation failed because the backend configuration for envelope listing is either missing or the feature is unsupported in the current environment.

## Facts
- Command: himalaya envelope list --folder INBOX
- Error: cannot list envelopes: feature not available, or backend configuration for this functionality is not set
- Exit code: 0 (Command executed but failed logically)

## Concepts
- himalaya CLI
- envelope listing
- backend configuration

_Importance: 5 · Confidence: 1_
