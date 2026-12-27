---
type: CommandRun
title: List ~/.hermes directories via terminal
description: post_tool_call hook output from terminal command
resource: agentmemory://observation/obs_my244u2u_ef34ab2d6b18
tags: ["terminal command", "file system listing", "cron jobs", "hermes configuration", "scratch cache", "commandrun"]
timestamp: 2026-12-24T22:08:05.958742+00:00
source: agentmemory
session_id: local-4b83fb3f3616a061885f1be4e6161ad0db171490b6f012eb7906aa4f26b84c2a
importance: 3
confidence: 1
---
# Summary

A terminal command was executed to inspect three ~/.hermes subdirectories (cache/scratch, cron, and root). The command completed successfully with exit code 0 in 182ms, revealing scratch files including mail archives and billing data, cron job entries, and the broader hermes application structure with config, auth, and cache directories.

## Facts
- Command: ls -la ~/.hermes/cache/scratch/ 2>/dev/null | head -30; ls ~/.hermes/cron 2>/dev/null | head; ls ~/.hermes/ | head -40
- Exit code: 0, status: ok, duration: 182ms
- Tool: terminal, task_id: cron:4146a8cc1cca:5301d6380dd846fcb4ec4531041ac969
- Scratch dir contains: bills.txt, gcp_billing.txt, mail_default_2026-12-24.txt, mail_gmail_2026-12-24.txt, parse_mail.py, voipms.txt
- Cron dir contains: admissions, catch_up_occurrences, deliveries.db, dispatch_held.json, email-inbox-triage
- Hermes root contains: auth.json, config.yaml, cache, bin, backups, SOUL.md

## Concepts
- terminal command
- file system listing
- cron jobs
- hermes configuration
- scratch cache

## Files
- `~/.hermes/cache/scratch/`
- `~/.hermes/cron/`
- `~/.hermes/`

_Importance: 3 · Confidence: 1_
