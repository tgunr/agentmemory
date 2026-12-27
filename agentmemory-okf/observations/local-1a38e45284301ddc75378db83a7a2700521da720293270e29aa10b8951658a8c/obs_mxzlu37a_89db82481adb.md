---
type: CommandRun
title: himalaya CLI lists Gmail email envelopes
description: Terminal command listing recent Gmail messages via himalaya
resource: agentmemory://observation/obs_mxzlu37a_89db82481adb
tags: ["himalaya email CLI", "Gmail envelope list", "terminal command", "commandrun"]
timestamp: 2026-12-23T04:00:19.126926+00:00
source: agentmemory
session_id: local-1a38e45284301ddc75378db83a7a2700521da720293270e29aa10b8951658a8c
importance: 3
confidence: 1
---
# Summary

A terminal command used the himalaya email CLI to list envelopes from a Gmail account, returning message metadata in table form. The output shows recent emails including security alerts, news digests, and email thread replies, confirming the CLI is configured and operational for the gmail account.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --account gmail --page-size 60 2&>1 | head -80
- Tool: terminal, status ok, duration 859 ms, no error
- Task ID: cron:4146a8cc1cca:0409455651fa42d08ab02f8377307b22
- Tool call ID: call_d41445d8ac2f50b74ec84018
- Output table columns: ID, FLAGS, SUBJECT, FROM, DATE, SIZE
- Sample messages include TurnKey security alert, Ground News daily digest, Plex sign-in notice, and multiple Re: Hermes Agent replies from davec@mac.com

## Concepts
- himalaya email CLI
- Gmail envelope list
- terminal command

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
