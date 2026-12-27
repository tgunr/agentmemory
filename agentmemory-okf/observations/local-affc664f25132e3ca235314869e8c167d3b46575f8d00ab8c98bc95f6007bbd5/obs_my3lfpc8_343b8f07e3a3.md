---
type: CommandRun
title: List emails via himalaya CLI
description: Ran himalaya envelope list to view recent emails
resource: agentmemory://observation/obs_my3lfpc8_343b8f07e3a3
tags: ["himalaya email CLI", "cron job email notifications", "terminal command execution", "commandrun"]
timestamp: 2026-12-25T23:00:12.680990+00:00
source: agentmemory
session_id: local-affc664f25132e3ca235314869e8c167d3b46575f8d00ab8c98bc95f6007bbd5
importance: 2
confidence: 1
---
# Summary

A terminal command was executed to list the 30 most recent email envelopes using the himalaya CLI for the default account. The command completed successfully in 1221 ms, returning a formatted table of email metadata including subjects, senders, dates, and sizes, with notable items including ZFS replication cron jobs and various newsletters.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --account default -s 30 2>&1 | head -45
- Exit status: ok, no error, duration 1221 ms
- Output table columns: ID, FLAGS, SUBJECT, FROM, DATE, SIZE
- Includes cron emails for syncoid-runner datasets alpha/www and beta/3cl from davec@carltontc.com
- Senders include Facebook, DIY Road Cases Store, Kickstarter Pledges, GoDaddy Renewals, Nextcloud, Canva, Etsy Sellers, and others

## Concepts
- himalaya email CLI
- cron job email notifications
- terminal command execution

_Importance: 2 · Confidence: 1_
