---
type: CommandRun
title: List Gmail envelopes via himalaya CLI
description: Terminal command listing 25 Gmail emails with metadata
resource: agentmemory://observation/obs_mxxzymt8_823f802a7717
tags: ["himalaya CLI", "email envelope listing", "Gmail API integration", "terminal command execution", "commandrun"]
timestamp: 2026-12-22T01:00:13.436652+00:00
source: agentmemory
session_id: local-4437cb398d9e6c0698dc30856f473dff1bf5359f33b58ea4dbbb737751c7d664
importance: 4
confidence: 1
---
# Summary

A terminal command was executed to list Gmail email envelopes using the himalaya CLI tool. The command succeeded in 820ms, returning 25 email records with metadata including ID, flags, subject, sender, date, and size. The inbox contains a mix of newsletters, notifications, and email thread replies to Hermes Agent from davec@mac.com.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --account gmail --page-size 25 &>1 | head -60
- Status: ok, duration 820ms, no error
- Tool call ID: call_89a95dbf9fc5e24feea655bc
- Task ID: cron:4146a8cc1cca:7576fafaf7e54c3da18c915e3aec4818
- Output shows 25 email records with columns: ID, FLAGS, SUBJECT, FROM, DATE, SIZE
- Emails include newsletters (Ground News, WebCatalog, MyMiniFactory, Quora Digest, Starlink, Google AI Studio, Nextdoor) and replies to Hermes Agent from davec@mac.com
- Most recent email: The Daily Ground Dec 21st from Ground News, 2026-12-22 00:46+00:00, 90.33 KiB
- Account used: gmail

## Concepts
- himalaya CLI
- email envelope listing
- Gmail API integration
- terminal command execution

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 4 · Confidence: 1_
