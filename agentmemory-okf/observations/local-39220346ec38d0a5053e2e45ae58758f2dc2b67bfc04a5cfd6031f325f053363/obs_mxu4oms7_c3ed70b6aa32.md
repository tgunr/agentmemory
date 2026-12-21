---
type: CommandRun
title: Inspected Hermes email config and triage files
description: Terminal grep/ls/find command run on ~/.hermes
resource: agentmemory://observation/obs_mxu4oms7_c3ed70b6aa32
tags: ["email configuration", "IMAP/SMTP", "cron jobs", "email triage", "environment variables", "commandrun"]
timestamp: 2026-12-19T08:01:20.215913+00:00
source: agentmemory
session_id: local-39220346ec38d0a5053e2e45ae58758f2dc2b67bfc04a5cfd6031f325f053363
importance: 4
confidence: 1
---
# Summary

A diagnostic terminal command was executed to inspect email environment variables in ~/.hermes/.env, list the cron directory, and locate triage-related files. The output confirms configured IMAP/SMTP/Gmail credentials (partially masked) and reveals multiple triage scripts and state files in the Hermes cache directory, indicating an active email triage automation setup.

## Facts
- Command exited with code 0; duration 202 ms
- .env lines 474-478 and 514-518 show EMAIL_ADDRESS, EMAIL_PASSWORD (***), EMAIL_IMAP_HOST, EMAIL_SMTP_HOST, EMAIL_ALLOWED_USERS, EMAIL_HOME_ADDRESS, GMAIL_APP_PW (***) with values partially masked
- ~/.hermes/cron contains: admissions, catch_up_occurrences, deliveries.db, dispatch_held.json, email-inbox-triage, email-inbox-triage.state.json, email-triage-lastrun, email-triage-state.json, executions.db, external-workers
- Triage-related files found under /home/davec/.hermes including cache/scratch/*.py scripts and .err/.out/.txt/.bak/.state.json artifacts

## Concepts
- email configuration
- IMAP/SMTP
- cron jobs
- email triage
- environment variables

## Files
- `~/.hermes/.env`
- `~/.hermes/cron`
- `/home/davec/.hermes/cache/scratch/triage_scan.py`
- `/home/davec/.hermes/cache/scratch/mail_triage2.py`
- `/home/davec/.hermes/cache/scratch/triage_probe_dec18.py`
- `/home/davec/.hermes/cache/scratch/triage_bodies.py`
- `/home/davec/.hermes/cache/scratch/triage_body.py`
- `/home/davec/.hermes/cache/scratch/triage_err.txt`
- `/home/davec/.hermes/cache/scratch/triage_2201.err`
- `/home/davec/.hermes/cache/scratch/triage_scored.txt`
- `/home/davec/.hermes/cache/scratch/triage_scan.out`
- `/home/davec/.hermes/email-triage-lastrun.txt.bak`

_Importance: 4 · Confidence: 1_
