---
type: CommandRun
title: himalaya email list query via terminal
description: Listed Gmail envelopes using himalaya CLI
resource: agentmemory://observation/obs_mxzc6ort_4f90b25fe5b7
tags: ["himalaya CLI email client", "Gmail envelope listing", "command-line email management", "commandrun"]
timestamp: 2026-12-22T23:30:10.793483+00:00
source: agentmemory
session_id: local-d8ee819fc1fb27e86abce44d312a8c85bcae1395aa09017caac238d615eb8b79
importance: 3
confidence: 1
---
# Summary

A terminal command used the himalaya CLI email client to list the 20 most recent Gmail envelopes. The command succeeded and returned a formatted table of email headers, revealing several Hermes Agent email threads and various other messages including security notifications and newsletters.

## Facts
- Ran command: /opt/homebrew/bin/himalaya envelope list --account gmail --page-size 20 2>&1 | head -40
- Command completed successfully in 792ms with no errors (status: ok)
- Task ID: cron:4146a8cc1cca:aae558cded044b63a3b178c239e9106a
- Output displayed email envelopes with ID, FLAGS, SUBJECT, FROM, DATE, SIZE columns
- Multiple "Re: Hermes Agent" emails from davec@mac.com appeared in results
- Other emails included Plex sign-in, Maker Forums, Ground News, Quora Digest, weather alerts

## Concepts
- himalaya CLI email client
- Gmail envelope listing
- command-line email management

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
