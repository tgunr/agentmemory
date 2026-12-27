---
type: CommandRun
title: Himalaya version check and cron directory listing
description: Terminal command executed: himalaya --version; date; ls ~/.hermes/cron/
resource: agentmemory://observation/obs_my3yakhz_797fc3e3d427
tags: ["himalaya email client", "cron job state management", "maildir", "macOS terminal", "commandrun"]
timestamp: 2026-12-26T05:00:08.135770+00:00
source: agentmemory
session_id: local-625607b972730e8b5cbe287442444d975ea16e1318e315fc0c40554fa0606557
importance: 4
confidence: 1
---
# Summary

A terminal command verified the himalaya email client version and inspected the ~/.hermes/cron/ directory. The output confirms himalaya v2.1.0 with extensive protocol support running on macOS aarch64, and reveals cron-mantained state files for email delivery and inbox triage operations.

## Facts
- himalaya v2.1.0 installed with backends: smtp, imap, jmap, gmail, m2dir, rustls-ring, msgraph, maildir, pimdir
- Build: macOS aarch64, git revision unknown
- Command ran Fri Dec 25 23:00:07 CST 2026 with exit code 0
- ~/.hermes/cron/ contains deliveries.db (155648 bytes), dispatch_held.json, email-inbox-triage.state.json, email-triage-state.json, and multiple .fire-*.lock files
- Directories in cron path: admissions, email-inbox-triage

## Concepts
- himalaya email client
- cron job state management
- maildir
- macOS terminal

## Files
- `~/.hermes/cron/deliveries.db`
- `~/.hermes/cron/email-inbox-triage.state.json`
- `~/.hermes/cron/email-triage-state.json`
- `~/.hermes/cron/dispatch_held.json`

_Importance: 4 · Confidence: 1_
