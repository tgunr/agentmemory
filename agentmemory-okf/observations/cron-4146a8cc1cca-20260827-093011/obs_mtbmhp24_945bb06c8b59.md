---
type: file_write
title: Create headless Gmail inbox triage script
description: Python script for automated email classification and prioritization
resource: agentmemory://observation/obs_mtbmhp24_945bb06c8b59
tags: ["IMAP email triage", "regex-based classification", "headless automation", "state management", "file_write"]
timestamp: 2026-08-27T14:33:22.969866+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260827_093011
importance: 6
confidence: 1
---
# Summary

The user created a Python utility designed to run as a cron job for triaging Gmail inboxes. It scans for urgent messages based on specific linguistic patterns (deadlines, requests) and filters out bulk mail, outputting a JSON summary of candidates for attention.

## Facts
- Uses imaplib to connect to imap.gmail.com:993
- Extracts app password from ~/.config/himalaya/config.toml
- Maintains state via ~/.hermes/mail-triage-state.json to avoid reprocessing
- Implements triage criteria: reply needed today, from key contacts, or deadline mentions
- Classifies emails into bulk, personal, and prioritized categories using regex

## Concepts
- IMAP email triage
- regex-based classification
- headless automation
- state management

## Files
- `~/.config/himalaya/config.toml`
- `~/.hermes/mail-triage-state.json`

_Importance: 6 · Confidence: 1_
