---
type: discovery
title: Email triage state files and triage_scan.py inspected
description: Ran terminal command in ~/.hermes to examine cron email-triage state and scan script
resource: agentmemory://observation/obs_mxu4oqjr_7514fdc52da4
tags: ["email triage", "IMAP incremental scan", "cron job", "watermark UID tracking", "dotenv credential loading", "discovery"]
timestamp: 2026-12-19T08:01:25.095900+00:00
source: agentmemory
session_id: local-39220346ec38d0a5053e2e45ae58758f2dc2b67bfc04a5cfd6031f325f053363
importance: 5
confidence: 1
---
# Summary

Investigated the email-triage cron infrastructure by inspecting state files and the scanning script. Found that only email-triage-state.json exists with a baseline established on 2026-08-29, while triage_scan.py implements a read-only IMAP incremental scan with two configured accounts and credential loading from a dotenv file. This reveals the current email triage architecture and watermark-based UID tracking approach.

## Facts
- Command ran in /home/davec/.hermes listing email-inbox-triage.state.json, email-triage-state.json, email-triage-lastrun, and cache/scratch/triage_scan.py
- email-inbox-triage.state.json and email-triage-lastrun do not exist
- email-triage-state.json shows account=default, email=davec@polymicro.net, last_run_ts=2026-08-29T17:35:00Z, last_max_id=111926, baseline_unread_ids=[111628], first_run=true
- triage_scan.py is a read-only incremental INBOX scan script for the email-triage cron job using imaplib
- triage_scan.py defines ACCOUNTS with default (imap.mail.me.com, after=369682) and gmail (imap.gmail.com, after=114724), credentials loaded from ~/.hermes/.env via env()
- Script output was truncated at credential check "if not acc[\"pw\"]:"

## Concepts
- email triage
- IMAP incremental scan
- cron job
- watermark UID tracking
- dotenv credential loading

## Files
- `~/.hermes/email-triage-state.json`
- `~/.hermes/cache/scratch/triage_scan.py`
- `~/.hermes/.env`

_Importance: 5 · Confidence: 1_
