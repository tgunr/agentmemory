---
type: CommandRun
title: List recent Gmail envelopes via himalaya
description: Retrieved 25 most recent envelopes from gmail account
resource: agentmemory://observation/obs_mxzzrjqs_bc15c0078770
tags: ["email management", "himalaya CLI", "Gmail envelope listing", "commandrun"]
timestamp: 2026-12-23T10:30:15.220607+00:00
source: agentmemory
session_id: local-bb290ec3fb6861301bc4e2814b65a0f0f7b3976508b107364f0a7dafaeaccd02
importance: 2
confidence: 1
---
# Summary

Ran himalaya to list the latest 25 Gmail envelopes. The inbox is dominated by a thread of "Re: Hermes Agent" replies from davec@mac.com, plus a few flagged unread messages including a TurnKey security alert about NGINX and Linux kernel updates, a holiday note from Harvey Tools, a Quora digest, and a Ground News daily. Output was truncated, so only the top portion of the list is captured.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --account gmail --page-size 25
- Status ok, duration 857ms, no error
- Output truncated after ~29 rows
- Multiple recent "Re: Hermes Agent" emails from davec@mac.com (IDs 114930-114944 range)
- Flagged unread: Harvey Tools holiday thank-you (114942), Quora Digest (114941), TurnKey security alert NGINX/Linux kernel (114935), Ground News Daily Ground Dec 22 (114933)
- Envelope IDs span 114929-114944; dates 2026-12-22 to 2026-12-23

## Concepts
- email management
- himalaya CLI
- Gmail envelope listing

_Importance: 2 · Confidence: 1_
