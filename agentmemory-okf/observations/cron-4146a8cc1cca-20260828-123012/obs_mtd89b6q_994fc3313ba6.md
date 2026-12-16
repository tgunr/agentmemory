---
type: CommandRun
title: Check Himalaya accounts and envelopes
description: List configured SMTP accounts and envelope status
resource: agentmemory://observation/obs_mtd89b6q_994fc3313ba6
tags: ["SMTP backend", "himalaya CLI", "account management", "commandrun"]
timestamp: 2026-08-28T17:30:29.471650+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260828_123012
importance: 3
confidence: 1
---
# Summary

The user attempted to audit existing Himalaya accounts and envelopes. While the account list was successfully retrieved, the envelope listing failed due to missing backend configuration for that specific feature.

## Facts
- One account named 'default' exists with 'SMTP' backend
- 'default' account is marked as the default account
- The command 'himalaya envelope list' failed with error: feature not available or backend configuration not set

## Concepts
- SMTP backend
- himalaya CLI
- account management

_Importance: 3 · Confidence: 1_
