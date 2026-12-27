---
type: CommandRun
title: himalaya Gmail envelope list via cron
description: Listed 20 Gmail email envelopes using himalaya CLI
resource: agentmemory://observation/obs_my0fu643_a0ad3f347c28
tags: ["himalaya CLI email client", "Gmail envelope list", "cron scheduled task", "commandrun"]
timestamp: 2026-12-23T18:00:11.379403+00:00
source: agentmemory
session_id: local-808cb8fe611cab1cdca7ff395aa7d97c6dfbcdacc508ccb34a432b893b6019f9
importance: 5
confidence: 1
---
# Summary

A cron-triggered terminal command ran himalaya to list 20 Gmail email envelopes. The command completed successfully in 819ms with no errors, returning a table of recent messages dominated by "Re: Hermes Agent" threads plus various newsletters and notifications.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --account gmail --page-size 20 2>&1 | tail -40
- Status: ok, duration 819ms, no error
- Triggered by cron task ID cron:4146a8cc1cca:32617d8d69374bcb91514344ecd59b97
- Output table includes 20 emails with ID, FLAGS, SUBJECT, FROM, DATE, SIZE columns
- Most subjects relate to "Re: Hermes Agent" from davec@mac.com
- Other senders include Atomm, VoIP.ms, Makera, Quora Digest, Internxt, Harvey Tools

## Concepts
- himalaya CLI email client
- Gmail envelope list
- cron scheduled task

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 5 · Confidence: 1_
