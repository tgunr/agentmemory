---
type: CommandRun
title: Searched iCloud Junk and Gmail Spam for recent emails
description: Ran himalaya CLI to list junk/spam messages after 2026-12-21
resource: agentmemory://observation/obs_mxyh4v43_3fd6539c1dee
tags: ["himalaya CLI email client", "email spam/junk folder search", "iCloud Mail", "Gmail", "commandrun"]
timestamp: 2026-12-22T09:00:57.603351+00:00
source: agentmemory
session_id: local-5f7a82ebd032be66ecb569a3a03dbf3d26865721f468864c63b63992741ca49a
importance: 4
confidence: 1
---
# Summary

A terminal command searched two email accounts for junk/spam messages received after 2026-12-21 using the himalaya CLI client. The iCloud default account returned five junk emails ranging from promotional ads to a Japanese-language refund notice, while the Gmail Spam folder was empty. The operation completed successfully with no errors.

## Facts
- Command used /opt/homebrew/bin/himalaya with --account default and --account gmail
- Searched iCloud Junk folder (-m Junk) and Gmail Spam folder (-m '[Gmail]/Spam') for messages after 2026-12-21
- iCloud Junk returned 5 emails (IDs: 267684, 267680, 267681, 267682, 267679) with subjects including retail ads, Christmas weekly ad, Fabletics, LinkedIn, and a Japanese refund notice
- Gmail Spam returned zero results (empty table)
- Command exit code was 0 with no error; duration was 1606ms

## Concepts
- himalaya CLI email client
- email spam/junk folder search
- iCloud Mail
- Gmail

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 4 · Confidence: 1_
