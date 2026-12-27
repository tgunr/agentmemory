---
type: CommandRun
title: List Gmail envelopes via himalaya CLI
description: Ran himalaya envelope list --account gmail --page-size 15
resource: agentmemory://observation/obs_my3apxfq_f9c49741ab2a
tags: ["himalaya CLI email client", "email envelope listing", "Gmail account access", "commandrun"]
timestamp: 2026-12-25T18:00:13.958913+00:00
source: agentmemory
session_id: local-e9d6b8a01e4d6a3018612254225a92bb863fba45fd8f726035a524236eb0aad9
importance: 4
confidence: 1
---
# Summary

A terminal command was executed to list email envelopes from a Gmail account using the himalaya CLI client. The command succeeded with exit code 0 in 716ms, returning 15 email entries with headers including ID, flags, subject, sender, date, and size. Several emails are part of an ongoing "Re: Hermes Agent" thread from davec@mac.com.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --account gmail --page-size 15 2>&1 | head -40
- Exit code: 0, status: ok, duration: 716ms
- 15 emails listed from Gmail account via himalaya CLI
- Multiple "Re: Hermes Agent" threads from davec@mac.com on 2026-12-25
- Other senders include Quora, Alexander Bell, Atomm, VoIP.ms, Procolored, Internxt

## Concepts
- himalaya CLI email client
- email envelope listing
- Gmail account access

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 4 · Confidence: 1_
