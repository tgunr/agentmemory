---
type: CommandRun
title: List Gmail emails via himalaya CLI
description: Ran himalaya envelope list for gmail account with page size 20
resource: agentmemory://observation/obs_mxxvoa39_4dfe3d3cc7da
tags: ["himalaya CLI email client", "Gmail envelope listing", "terminal command execution", "commandrun"]
timestamp: 2026-12-21T23:00:11.925312+00:00
source: agentmemory
session_id: local-638237e15af68729864c08e8b4bcc662c7245719e746c70fdcd58bcba6a8c40f
importance: 3
confidence: 1
---
# Summary

The agent executed a terminal command to list the 20 most recent Gmail envelopes using the himalaya CLI email client. The command completed successfully in 1063ms, returning a table of email metadata including IDs, flags, subjects, senders, dates, and sizes. Several emails were marked with flagged status, and multiple threads related to Hermes Agent were visible in the inbox.

## Facts
- Command executed: /opt/homebrew/bin/himalaya envelope list --account gmail --page-size 20 2&>1 | tail -40
- Tool: terminal, duration: 1063ms, status: ok, no error
- Task ID: cron:4146a8cc1cca:81f4465a127649bba20a1e9d9c017c81
- Output shows 20 Gmail emails with IDs ranging from 114854 to 114871
- Flagged emails (asterisk) include IDs 114871, 114869, 114864, 114862, 114858, 114857, 114856, 114855
- Notable subjects include WebCatalog sign-in code, Hermes Agent replies, Starlink Christmas offer, Google AI Studio Gemini 4 Neon

## Concepts
- himalaya CLI email client
- Gmail envelope listing
- terminal command execution

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
