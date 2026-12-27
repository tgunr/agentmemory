---
type: CommandRun
title: Listed Gmail email envelopes via himalaya CLI
description: Terminal command retrieved 30 envelopes from Gmail account
resource: agentmemory://observation/obs_mxyolzzs_a2374afb3468
tags: ["himalaya email CLI", "IMAP envelope listing", "Gmail account access", "commandrun"]
timestamp: 2026-12-22T12:30:14.392797+00:00
source: agentmemory
session_id: local-d199fc5fd2b97ac9d1af3d36a14026981dfb4ccaee669d21a8c548f692b1d596
importance: 4
confidence: 1
---
# Summary

A terminal command used the himalaya email CLI to list envelopes from a Gmail account. The command succeeded in 815ms and returned a formatted table of recent emails, showing correspondents including davec@mac.com (multiple "Re: Hermes Agent" threads), Quora Digest, Ground News, and various services. This provides a snapshot of the user's inbox activity around December 21-22, 2026.

## Facts
- Command executed: /opt/homebrew/bin/himalaya envelope list --account gmail --page-size 30 2&>1 | head -50
- Tool status: ok, duration 815ms, no error
- Output table columns: ID, FLAGS, SUBJECT, FROM, DATE, SIZE
- Most recent emails from davec@mac.com with subject "Re: Hermes Agent" dated 2026-12-22 04:31, 03:31, 02:32 (-06:00)
- Other senders include Quora Digest, Ground News, WebCatalog, Starlink, Google AI Studio, Nextdoor, MyMiniFactory
- Email IDs observed range from 114856 to 114892; sizes range from 6.33 KiB to 106.48 KiB
- Several messages flagged with asterisk (*) in FLAGS column

## Concepts
- himalaya email CLI
- IMAP envelope listing
- Gmail account access

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 4 · Confidence: 1_
