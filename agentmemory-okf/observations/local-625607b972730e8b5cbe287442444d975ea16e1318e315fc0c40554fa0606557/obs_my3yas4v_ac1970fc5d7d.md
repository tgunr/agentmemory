---
type: CommandRun
title: himalaya email envelope list for default and gmail accounts
description: Cron task listing recent INBOX emails via terminal
resource: agentmemory://observation/obs_my3yas4v_ac1970fc5d7d
tags: ["himalaya email client", "IMAP envelope listing", "cron job automation", "commandrun"]
timestamp: 2026-12-26T05:00:18.031239+00:00
source: agentmemory
session_id: local-625607b972730e8b5cbe287442444d975ea16e1318e315fc0c40554fa0606557
importance: 3
confidence: 1
---
# Summary

A cron-triggered terminal command used himalaya to list the 25 most recent envelopes from INBOX for both default and gmail accounts. The command completed successfully in 1.775s and returned a formatted table of email metadata including subjects, senders, dates, and sizes, with output truncated before the gmail section completed.

## Facts
- Tool: terminal, duration: 1775ms, status: ok, no error
- Command ran himalaya envelope list for accounts "default" and "gmail" on INBOX with -s 25 -w 200
- Task ID: cron:4146a8cc1cca:637f9bac01934cffaac668b7b6f3f44e
- Output includes email ID, flags, subject, from, date, size for default account
- Sample emails: scam warning from Northridge Safety Posts, cron sync jobs from davec@carltontc.com, Facebook login alert, DIY Road Cases holiday email
- Output truncated after showing ~20 rows; gmail account section header present but content cut off

## Concepts
- himalaya email client
- IMAP envelope listing
- cron job automation

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
