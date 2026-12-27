---
type: CommandRun
title: Listed Gmail INBOX envelopes via himalaya CLI
description: Ran terminal command to list recent Gmail inbox messages
resource: agentmemory://observation/obs_mxzs9vlm_7e9af1d0e90f
tags: ["himalaya email CLI", "Gmail IMAP envelope listing", "commandrun"]
timestamp: 2026-12-23T07:00:33.466513+00:00
source: agentmemory
session_id: local-b5e1b352a374ba4b12b770a67f314fe29046730228ccabaf511521482485a949
importance: 3
confidence: 1
---
# Summary

A terminal command used the himalaya CLI to list the most recent Gmail INBOX envelopes, outputting a formatted table of 20 messages. The inbox contains numerous "Re: Hermes Agent" threads from davec@mac.com alongside flagged system and newsletter emails. This is a routine mail inspection with no errors.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --account gmail -m INBOX -s 20 2>&1 | tail -40
- Tool: terminal; status: ok; duration: 983 ms; no error
- Listed Gmail INBOX envelopes with columns ID, FLAGS, SUBJECT, FROM, DATE, SIZE
- Multiple "Re: Hermes Agent" emails from davec@mac.com dated 2026-12-22 to 2026-12-23
- Flagged emails include TurnKey security alert, The Daily Ground, Quora, and Plex new sign-in
- Visible email IDs range from 114924 to 114939; sizes range from 6.24 KiB to 11.05 KiB

## Concepts
- himalaya email CLI
- Gmail IMAP envelope listing

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
