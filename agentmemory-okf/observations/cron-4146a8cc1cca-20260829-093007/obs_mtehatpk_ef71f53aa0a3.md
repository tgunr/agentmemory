---
type: Error
title: himalaya envelope list fails: backend feature not configured
description: Email CLI cannot list envelopes — missing backend configuration
resource: agentmemory://observation/obs_mtehatpk_ef71f53aa0a3
tags: ["himalaya CLI", "email envelope listing", "backend configuration", "IMAP backend", "CLI error diagnosis", "error"]
timestamp: 2026-08-29T14:31:22.853285+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260829_093007
importance: 4
confidence: 1
---
# Summary

Attempting to list up to 10 email envelopes with the himalaya CLI failed because the envelope-listing backend feature is either not enabled or not configured. Troubleshooting should start with himalaya's --debug/--trace flags and reviewing the account backend configuration (e.g., IMAP/folder settings) in the himalaya config file.

## Facts
- Command run: timeout 60 himalaya envelope list --page-size 10 2>&1 | head -60
- Error message: "cannot list envelopes: feature not available, or backend configuration for this functionality is not set"
- Suggested diagnostics: run with --debug for spantrace logs, --trace for verbose logs with backtrace
- Exit code reported as 0 because the output was piped through head; the underlying himalaya call failed

## Concepts
- himalaya CLI
- email envelope listing
- backend configuration
- IMAP backend
- CLI error diagnosis

## Files
- `~/.config/himalaya/config.toml`

_Importance: 4 · Confidence: 1_
