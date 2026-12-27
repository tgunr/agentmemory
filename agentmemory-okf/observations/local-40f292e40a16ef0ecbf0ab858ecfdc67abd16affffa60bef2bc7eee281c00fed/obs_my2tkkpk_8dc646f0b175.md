---
type: CommandRun
title: Himalaya Gmail envelope list executed via terminal
description: Cron task listing recent Gmail email headers
resource: agentmemory://observation/obs_my2tkkpk_8dc646f0b175
tags: ["himalaya CLI", "Gmail", "cron", "terminal command", "commandrun"]
timestamp: 2026-12-25T10:00:10.712909+00:00
source: agentmemory
session_id: local-40f292e40a16ef0ecbf0ab858ecfdc67abd16affffa60bef2bc7eee281c00fed
importance: 5
confidence: 1
---
# Summary

A terminal command ran the himalaya CLI to list Gmail email envelopes, returning a formatted table of 15 recent messages. The command succeeded with exit code 0 and took 712ms, showing mostly replies to "Hermes Agent" plus several flagged emails from various senders.

## Facts
- Tool: terminal, command: /opt/homebrew/bin/himalaya envelope list --account gmail --page-size 15 2>&1 | tail -40
- Status: ok, exit_code: 0, duration_ms: 712
- Tool call ID: call_87e1a3625d5b308a42ef50e1
- Task ID: cron:4146a8cc1cca:3f6d178e49694aa496a5a4e82b271712
- Output is a table of 15 email envelopes with columns ID, FLAGS, SUBJECT, FROM, DATE, SIZE
- Most messages are "Re: Hermes Agent" from davec@mac.com; some flagged (*) from Quora Digest, Jean-Christophe Helary, Ground News, Kilo

## Concepts
- himalaya CLI
- Gmail
- cron
- terminal command

_Importance: 5 · Confidence: 1_
