---
type: CommandRun
title: Listed Gmail email envelopes via himalaya CLI
description: Ran himalaya envelope list for gmail account with page-size 20
resource: agentmemory://observation/obs_mxxm13q9_be4f90546ed1
tags: ["himalaya email CLI", "Gmail envelope listing", "email headers", "commandrun"]
timestamp: 2026-12-21T18:30:14.049283+00:00
source: agentmemory
session_id: local-454fb47326cdea612dba182764de0863fea7ebb56050700e644870ae7ee7600b
importance: 3
confidence: 1
---
# Summary

The agent ran the himalaya email CLI to list the most recent Gmail envelope headers. The command succeeded and returned a formatted table of recent messages, useful for reviewing inbox state without opening full email bodies.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --account gmail --page-size 20 2&>1 | tail -30
- Status: ok, duration 839ms, no error
- Task ID: cron:4146a8cc1cca:dbbc3fefaca44674ac171a0473fa047f
- Output is a table of email envelopes with ID, flags, subject, from, date, size columns
- Emails include subjects from Google AI Studio, Nextdoor, Link, davec@mac.com (Re: Hermes Agent thread), Google Payments, and Atomm
- Some messages flagged with asterisk, others unflagged; dates clustered around 2026-12-21

## Concepts
- himalaya email CLI
- Gmail envelope listing
- email headers

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
