---
type: CommandRun
title: List email envelopes via Himalaya CLI
description: Ran himalaya envelope list on default account showing ~15 recent emails
resource: agentmemory://observation/obs_mxz4oow7_19dcd5593682
tags: ["Himalaya email client", "command line email", "envelope list", "commandrun"]
timestamp: 2026-12-22T20:00:13.831654+00:00
source: agentmemory
session_id: local-ef96bfec8f93bb18899c859ce0ddd72b6e35e592d836f0affdca02e6f50a9747
importance: 2
confidence: 1
---
# Summary

The terminal executed the Himalaya email CLI to list envelopes from the default account, returning a formatted table of roughly 15 recent messages all dated 2026-12-22. The command completed successfully in 1119 milliseconds with no errors. This is a routine email listing operation showing sender, subject, date, and size for each envelope.

## Facts
- Tool: terminal; command: /opt/homebrew/bin/himalaya envelope list --account default --page-size 30 2&>1 | head -80
- Status: ok; duration 1119ms; task_id cron:4146a8cc1cca:ca96262a10304219ac088839fad1caf2; tool_call_id call_81d8656bcbda248c8e594cb0
- Output table shows 15 email envelopes with IDs 369979 through 369993, all dated 2026-12-22
- Senders include Kickstarter Pledges, PlantSnap, TurboTax, TMDB, Amazon.com, DAV, 23andMe, Military Star, Politicrossing, and others
- Each row displays ID, flags, subject, from address, date, and message size in KiB

## Concepts
- Himalaya email client
- command line email
- envelope list

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 2 · Confidence: 1_
