---
type: CommandRun
title: himalaya envelope list queries default email account
description: Terminal command listing 60 emails with keyword grep filter
resource: agentmemory://observation/obs_mxza1r3l_ed40c0067624
tags: ["himalaya CLI", "email envelope list", "command-line email client", "cron", "email filtering", "grep", "commandrun"]
timestamp: 2026-12-22T22:30:21.297640+00:00
source: agentmemory
session_id: local-3ba52f5366f25a8e09db7c54eb08562b1b2d7e72288cb8da53053092e6d9eff9
importance: 4
confidence: 1
---
# Summary

A terminal command used the himalaya CLI to list email envelopes from the default account, first filtering for priority keywords then displaying the full first page. The command succeeded, surfacing two keyword-matched messages and a recent inbox snapshot including cron job notifications, shipping confirmations, and political mail.

## Facts
- Ran /opt/homebrew/bin/himalaya envelope list --account default --page-size 60 with a grep filter for manager, family, mom, dad, deadline, urgent, due, invoice, reply, question, action required
- Grep matched two emails: GoDaddy Domain Status Alert (ID 369972) and TuneFab Holiday Sale (ID 369948)
- Full envelope list showed IDs 369996 through 370007 with subjects, senders, dates, and sizes
- Notable entries include Amazon shipments, cron syncoid-runner notices from davec@carltondc.com, Rep. Luttrell update, Brandon Gill for Congress, and LM Studio
- Command completed successfully: status ok, duration 3203 ms, no error

## Concepts
- himalaya CLI
- email envelope list
- command-line email client
- cron
- email filtering
- grep

_Importance: 4 · Confidence: 1_
