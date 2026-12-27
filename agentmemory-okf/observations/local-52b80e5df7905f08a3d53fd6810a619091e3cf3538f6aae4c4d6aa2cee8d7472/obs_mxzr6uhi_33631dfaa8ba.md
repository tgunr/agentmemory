---
type: CommandRun
title: Ran himalaya CLI to list email envelopes
description: Terminal command checked version and listed 20 envelopes from default account
resource: agentmemory://observation/obs_mxzr6uhi_33631dfaa8ba
tags: ["himalaya email client", "IMAP/SMTP email", "command line interface", "correo electrónico", "commandrun"]
timestamp: 2026-12-23T06:30:12.438944+00:00
source: agentmemory
session_id: local-52b80e5df7905f08a3d53fd6810a619091e3cf3538f6aae4c4d6aa2cee8d7472
importance: 4
confidence: 1
---
# Summary

A terminal command was executed to verify the himalaya email client installation and list recent email envelopes from the default account. The output confirmed himalaya v2.1.0 with multiple protocol backends and displayed a table of 20 emails with IDs, subjects, senders, dates, and sizes, showing a mix of system monitoring, cron job results, and personal correspondence.

## Facts
- Command: /opt/homebrew/bin/himalaya --version followed by himalaya envelope list --account default --page-size 20
- Himalaya v2.1.0 built on macos aarch64 with features: smtp, imap, jmap, gmail, m2dir, rustls-ring, msgraph, maildir, pimdir
- Command completed successfully (status: ok, duration: 2038ms, no error)
- Listed email envelopes including Sanoid/Syncoid monitoring alerts, cron job notifications, marketing emails, and security notices dated 2026-12-22 to 2026-12-23
- Task ID: cron:4146a8cc1cca:b534c045eaac4489bcfca7ce453df946

## Concepts
- himalaya email client
- IMAP/SMTP email
- command line interface
- correo electrónico

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 4 · Confidence: 1_
