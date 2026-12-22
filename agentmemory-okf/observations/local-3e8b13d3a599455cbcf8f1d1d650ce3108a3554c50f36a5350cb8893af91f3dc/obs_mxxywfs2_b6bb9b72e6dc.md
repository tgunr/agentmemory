---
type: CommandRun
title: Himalaya Gmail envelope list executed via terminal
description: Listed INBOX emails using himalaya CLI tool
resource: agentmemory://observation/obs_mxxywfs2_b6bb9b72e6dc
tags: ["himalaya email client", "Gmail IMAP", "terminal command", "envelope list", "commandrun"]
timestamp: 2026-12-22T00:30:31.394796+00:00
source: agentmemory
session_id: local-3e8b13d3a599455cbcf8f1d1d650ce3108a3554c50f36a5350cb8893af91f3dc
importance: 3
confidence: 1
---
# Summary

A terminal command ran himalaya to list Gmail INBOX envelope headers. It completed successfully in 887ms without errors, returning email metadata including subjects, senders, dates, and sizes for up to 45 messages.

## Facts
- Command: cd ~ && /opt/homebrew/bin/himalaya -a gmail envelope list -m INBOX -s 45 -w 160 2>&1 | head -55
- Tool name: terminal
- Status: ok, is_error: false, error_message: null
- Duration: 887 ms
- Task ID: cron:4146a8cc1cca:88aa6dfe7c8f44f19be384a520a28705
- Tool call ID: call_01ab66ccd9c25115cb274b48
- Output displayed email envelope table with columns: ID, FLAGS, SUBJECT, FROM, DATE, SIZE
- Multiple emails with subject "Re: Hermes Agent" from davec@mac.com visible in results

## Concepts
- himalaya email client
- Gmail IMAP
- terminal command
- envelope list

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
