---
type: CommandRun
title: Listed Gmail envelopes via himalaya CLI
description: terminal command ran himalaya envelope list for gmail account
resource: agentmemory://observation/obs_mxyrtpxu_f2625a91ac0f
tags: ["email CLI", "himalaya", "Gmail envelope listing", "commandrun"]
timestamp: 2026-12-22T14:00:13.458375+00:00
source: agentmemory
session_id: local-d81694ee7644d51e20823d9ea1218ac2596f8d715fe3d4644d7ac249fbe785fc
importance: 4
confidence: 1
---
# Summary

A terminal command used the himalaya CLI to list email envelopes from a Gmail account, returning a formatted table of recent messages. The output included sender, subject, date, size, and flags, with multiple Re: Hermes Agent threads from davec@mac.com and newsletters from Quora and Ground News. The command completed successfully in 1057ms with no errors.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --account gmail --page-size 25 2>&1 | head -50
- Tool: terminal, duration 1057ms, status ok, is_error false, error_message null
- Task ID: cron:4146a8cc1cca:30f6951c7c444f6e908164232eeab6eb
- Output is a table of email envelopes with columns ID, FLAGS, SUBJECT, FROM, DATE, SIZE
- Senders include Quora Suggested Spaces, Quora Digest, Shapr3D, davec@mac.com (Re: Hermes Agent threads), Ground News
- Several envelopes flagged with * indicator
- Most recent email dated 2026-12-22 13:45+00:00

## Concepts
- email CLI
- himalaya
- Gmail envelope listing

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 4 · Confidence: 1_
