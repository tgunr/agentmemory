---
type: CommandRun
title: himalaya Gmail envelope search executed
description: Searched Gmail INBOX for emails after 2026-12-19 excluding davec
resource: agentmemory://observation/obs_mxy6esk2_9364a7944c7a
tags: ["himalaya CLI", "Gmail envelope search", "terminal command execution", "commandrun"]
timestamp: 2026-12-22T04:00:45.074667+00:00
source: agentmemory
session_id: local-0642ac7123d73f632d861321f3f0333db3ba6f7aa95c5e8adb050a4ced389897
importance: 5
confidence: 1
---
# Summary

A terminal command ran himalaya to search the Gmail INBOX for messages after 2026-12-19 excluding sender davec. The command completed successfully in 1067ms, returning a formatted table of recent emails with IDs, subjects, senders, dates, and sizes. Output was filtered to remove Hermes Agent messages and limited to the last 45 results.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope search --account gmail -m INBOX -s 40 -- 'after 2026-12-19 and not from davec'
- Output filtered with grep -v 'Hermes Agent' and tail -45
- Status: ok, duration: 1067ms, no error
- Task ID: cron:4146a8cc1cca:c9979828e46547079e747539d456ca59
- Results included emails from Ground News, WebCatalog, MyMiniFactory, Quora Digest, Starlink, Google AI Studio, Nextdoor, Link, and Google Payments

## Concepts
- himalaya CLI
- Gmail envelope search
- terminal command execution

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 5 · Confidence: 1_
