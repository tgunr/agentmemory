---
type: discovery
title: Inspect Email Triage Cron State and Job Config
description: Analyzing email triage state files and scheduled jobs
resource: agentmemory://observation/obs_mxnrif28_3b8ed8d59f2e
tags: ["cron job state", "headless IMAP", "email triage", "imaplib", "batch processing", "discovery"]
timestamp: 2026-12-14T21:05:58.208400+00:00
source: agentmemory
session_id: local-2f3b87b154ce50c6b7a93e6d4da548a26b15116c4b8a993729fbb5c73c2f2fa3
importance: 5
confidence: 1
---
# Summary

The user executed a command to inspect multiple state files and the jobs configuration related to email triage. The output reveals the current operational status, limitations in account coverage (technical vs. personal accounts), and the criteria used for identifying priority emails.

## Facts
- Cron job state files located in ~/.hermes/cron/ track email triage progress.
- The system uses headless IMAP via imaplib to access davec@polymicro.net (Gmail).
- Current triage logic fails to access personal/family accounts (iCloud, neesee@mac.com) due to lack of app passwords/keychain access.
- The `email-inbox-triage` skill excludes macOS apple-mcp (GUI Mail.app) to ensure reliability during scheduled/locked-screen runs.
- Most recent triage result: 0 priority matches found among 13 new messages (all identified as bulk noise).

## Concepts
- cron job state
- headless IMAP
- email triage
- imaplib
- batch processing

## Files
- `~/.hermes/cron/email-inbox-triage.state.json`
- `~/.hermes/cron/email-triage-state.json`
- `~/.hermes/cron/jobs.json`
- `~/.config/himalaya/config.toml`

_Importance: 5 · Confidence: 1_
