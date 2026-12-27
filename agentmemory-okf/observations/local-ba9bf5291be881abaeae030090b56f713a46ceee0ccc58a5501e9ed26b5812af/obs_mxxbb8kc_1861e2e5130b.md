---
type: CommandRun
title: himalaya CLI lists Gmail envelopes
description: Ran terminal command to enumerate recent Gmail emails
resource: agentmemory://observation/obs_mxxbb8kc_1861e2e5130b
tags: ["himalaya CLI", "email envelope listing", "Gmail", "commandrun"]
timestamp: 2026-12-21T13:30:11.100440+00:00
source: agentmemory
session_id: local-ba9bf5291be881abaeae030090b56f713a46ceee0ccc58a5501e9ed26b5812af
importance: 3
confidence: 1
---
# Summary

The terminal executed the himalaya email CLI to list the 20 most recent Gmail envelopes. The command completed successfully in 657ms and returned a formatted table of email metadata without modifying any files. This was a read-only enumeration of the Gmail inbox via the himalaya envelope list subcommand.

## Facts
- Tool: terminal, command: /opt/homebrew/bin/himalaya envelope list --account gmail --page-size 20 2>& | head -40
- Status: ok, duration: 657 ms, task_id: cron:4146a8cc1cca:dd6ad87e06434ed7a086bd4fe5e5bce2
- Returned a table of 20 Gmail envelopes with ID, flags, subject, from, date, and size columns
- Notable subjects include Ollama models announcement, Internxt sale, Quora Digest, Tailscale welcome, and a Hermes Agent thread
- Email IDs observed range from 114811 to 114828

## Concepts
- himalaya CLI
- email envelope listing
- Gmail

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
