---
type: CommandRun
title: Himalaya envelope list run via terminal
description: Listed filtered email envelopes from default account
resource: agentmemory://observation/obs_my325b4f_7c8e5f3d8c0d
tags: ["CLI email client", "himalaya envelope list", "command-line email filtering", "commandrun"]
timestamp: 2026-12-25T14:00:14.991378+00:00
source: agentmemory
session_id: local-9ac07652da10c3ac2e428c7d6a8dd011892e5f5ba86408c28845cd6de3453f42
importance: 4
confidence: 1
---
# Summary

A terminal command was executed to list email envelopes using the himalaya CLI, applying a grep exclusion filter to remove common marketing and system notification senders, then limiting output to 60 rows. The command succeeded and returned a formatted table of recent emails spanning December 24-25, 2026, including system monitoring alerts from root and various personal and commercial messages.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --account default --page-size 60 2>& | grep -v -E \"Kickstarter|Medium|Readwise|Quora|Internxt|Chronicle|Substack|LinkedIn|Vanguard|Chase|USAA|Fidelity|Cron <root@pve>\" | head -60
- Tool: terminal, status: ok, duration: 1939 ms
- Output is a table with columns: ID, FLAGS, SUBJECT, FROM, DATE, SIZE
- Sender filter excluded marketing and system senders including Kickstarter, Medium, Readwise, Quora, Substack, LinkedIn, Vanguard, Chase, USAA, Fidelity, and Cron root@pve
- Visible emails dated 2026-12-24 to 2026-12-25 from senders including root (Sanoid/Syncoid monitoring), Instagram, ConservativeSense.com, ROCKLER, Northridge Recommendation Posts, Ruben, Etsy Sellers, Apple, Polymaker
- Email sizes ranged from approximately 8 KiB to 214 KiB

## Concepts
- CLI email client
- himalaya envelope list
- command-line email filtering

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 4 · Confidence: 1_
