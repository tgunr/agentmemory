---
type: CommandRun
title: himalaya envelope list for Gmail account
description: Listed 5 email envelopes via CLI email client, exit code 0
resource: agentmemory://observation/obs_my38kosx_14791bd1ff3a
tags: ["himalaya email client", "email envelope listing", "Gmail CLI access", "commandrun"]
timestamp: 2026-12-25T17:00:10.257480+00:00
source: agentmemory
session_id: local-31413c47c5de16941cd2e7f23da773b03cbfd1cefbe3ef0ddb9eaf045d71b79b
importance: 3
confidence: 1
---
# Summary

A terminal command ran himalaya to list the most recent 5 email envelopes from the Gmail account. The command succeeded with exit code 0 and returned a table of message IDs, flags, subjects, senders, dates, and sizes, providing a snapshot of recent inbox activity.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --account gmail --page-size 5
- Tool: terminal, duration 800ms, status ok, no error
- Emails listed: two "Turn the crank. Six cold ones rise." from Atomm, "VoIP.ms - Low Balance", "Merry Christmas from the Procolored Family!", "Re: Hermes Agent" from davec@mac.com
- Email IDs ranged from 115042 to 115049, sizes from 3.79 KiB to 34.69 KiB

## Concepts
- himalaya email client
- email envelope listing
- Gmail CLI access

_Importance: 3 · Confidence: 1_
