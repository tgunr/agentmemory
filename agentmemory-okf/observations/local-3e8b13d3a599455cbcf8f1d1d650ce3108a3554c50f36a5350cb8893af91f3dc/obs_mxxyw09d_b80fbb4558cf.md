---
type: CommandRun
title: himalaya version check and cron directory listing
description: post_tool_call hook output from terminal command execution
resource: agentmemory://observation/obs_mxxyw09d_b80fbb4558cf
tags: ["himalaya email client", "macos aarch64", "cron jobs", "~/.hermes/cron", "commandrun"]
timestamp: 2026-12-22T00:30:11.281054+00:00
source: agentmemory
session_id: local-3e8b13d3a599455cbcf8f1d1d650ce3108a3554c50f36a5350cb8893af91f3dc
importance: 3
confidence: 1
---
# Summary

A terminal command was executed to check himalaya's version and list the ~/.hermes/cron directory. Himalaya v2.1.0 is installed with extensive protocol support including smtp, imap, jmap, gmail, msgraph, and maildir. The cron directory contains job scheduling files, email triage state files, and multiple historical backups of jobs.json, indicating an active automated email processing setup on macOS.

## Facts
- himalaya v2.1.0 installed at /opt/homebrew/bin/himalaya on macos aarch64
- Enabled features: smtp, imap, jmap, gmail, m2dir, rustls-ring, msgraph, maildir, pimdir
- Command exit code: 0, duration: 1053ms, no error
- ~/.hermes/cron contains admissions, catch_up_occurrences, deliveries.db, dispatch_held.json, email-inbox-triage files, executions.db, jobs.json with multiple dated backups, notepad.db, output, persisted_error_recoveries.jsonl
- jobs.json backups exist for 20260805, 20260823, 20261005-0212, 20261215-okfworkdir, disable-kilo-models, disable-mail

## Concepts
- himalaya email client
- macos aarch64
- cron jobs
- ~/.hermes/cron

## Files
- `/opt/homebrew/bin/himalaya`
- `~/.hermes/cron`

_Importance: 3 · Confidence: 1_
