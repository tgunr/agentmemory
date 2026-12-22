---
type: CommandRun
title: List Gmail envelopes via Himalaya CLI
description: Ran himalaya envelope list for gmail account, filtered and limited output
resource: agentmemory://observation/obs_mxvwy88b_6349fa24c14d
tags: ["Himalaya CLI", "Gmail", "envelope list", "commandrun"]
timestamp: 2026-12-20T14:00:23.337190+00:00
source: agentmemory
session_id: local-509c3490142a949675afb967c12013066ef340597a8dd7789d5e2707d5a20513
importance: 3
confidence: 1
---
# Summary

Ran the Himalaya CLI to list Gmail envelopes, applying a filter to exclude "Re: Hermes Agent" threads and limiting output to 40 rows. The result displays message metadata including IDs, flags, subjects, senders, dates, and sizes for recent emails from Dec 19-20, 2026. This provides an overview of inbox activity for the gmail account.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --account gmail --page-size 60
- Output filtered with grep -v "Re: Hermes Agent" and head -40
- Table columns: ID, FLAGS, SUBJECT, FROM, DATE, SIZE
- Emails dated between 2026-12-19 and 2026-12-20
- Senders include Harvey Tools, Quora Digest, Ollama, Apple, Ground News, Shop, Gridfinity Generator, Atomm, Greenlite Holdings
- FLAGS column shows "*" for most messages; message ID 114754 has no flag
- Email sizes range from ~15 KiB to ~107 KiB

## Concepts
- Himalaya CLI
- Gmail
- envelope list

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
