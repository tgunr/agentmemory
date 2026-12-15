---
type: CommandRun
title: List Gmail Inbox Messages
description: Running himalaya CLI to fetch recent email headers
resource: agentmemory://observation/obs_mxnrer3n_66ec9aca0812
tags: ["CLI email client", "himalaya", "Gmail API", "commandrun"]
timestamp: 2026-12-14T21:03:07.187289+00:00
source: agentmemory
session_id: local-04bd2001e7ee5e33fd8e61eeaf3c8fce292b642455825e6a51161f8bf1439fb8
importance: 2
confidence: 1
---
# Summary

The user executed a terminal command using the himalaya CLI to inspect the Gmail inbox. This was used to retrieve a tabular list of recent email metadata including IDs, flags, subjects, senders, dates, and sizes.

## Facts
- Command used: himalaya -a gmail envelope list -m INBOX -s 5
- Retrieved 5 recent emails from the INBOX
- Recent subjects include: "Hermes Agent just got its biggest usability overhaul ever", "Re: Hermes Agent", and "Follow up on Qdrant security incident"

## Concepts
- CLI email client
- himalaya
- Gmail API

_Importance: 2 · Confidence: 1_
