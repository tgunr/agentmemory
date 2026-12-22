---
type: CommandRun
title: himalaya CLI lists unread Gmail emails
description: Terminal command listing unread envelopes from default and gmail accounts
resource: agentmemory://observation/obs_mxxvor55_d63f5d344dbd
tags: ["himalaya email CLI", "Gmail unread messages", "envelope list", "commandrun"]
timestamp: 2026-12-21T23:00:34.025392+00:00
source: agentmemory
session_id: local-638237e15af68729864c08e8b4bcc662c7245719e746c70fdcd58bcba6a8c40f
importance: 4
confidence: 1
---
# Summary

A terminal command was executed to list unread email envelopes using the himalaya CLI for both default and Gmail accounts. The Gmail account returned multiple unread messages with senders, subjects, timestamps, and sizes, all dated December 21, 2026. The command completed successfully without errors.

## Facts
- Tool: terminal, command: /opt/homebrew/bin/himalaya envelope list --account default --page-size 100 and --account gmail --page-size 100
- Status: ok, no error, duration 3671ms, task_id cron:4146a8cc1cca:81f4465a127649bba20a1e9d9c017c81
- Gmail unread emails displayed include subjects from WebCatalog, MyMiniFactory, Quora Digest, Starlink, Google AI Studio, Nextdoor, Link, davec@mac.com, Google Payments
- Email dates range from 2026-12-21 07:07-08:00 to 22:47+00:00, sizes from ~9 KiB to ~106 KiB
- Output truncated after showing ~17 unread Gmail messages

## Concepts
- himalaya email CLI
- Gmail unread messages
- envelope list

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 4 · Confidence: 1_
