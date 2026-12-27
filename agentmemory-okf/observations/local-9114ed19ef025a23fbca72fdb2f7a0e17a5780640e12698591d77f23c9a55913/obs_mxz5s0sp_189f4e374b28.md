---
type: CommandRun
title: List iCloud Junk and Gmail Spam emails via himalaya CLI
description: Terminal command executed to review spam folders across two email accounts
resource: agentmemory://observation/obs_mxz5s0sp_189f4e374b28
tags: ["himalaya email CLI", "junk/spam folder listing", "terminal command execution", "commandrun"]
timestamp: 2026-12-22T20:30:48.841945+00:00
source: agentmemory
session_id: local-9114ed19ef025a23fbca72fdb2f7a0e17a5780640e12698591d77f23c9a55913
importance: 3
confidence: 1
---
# Summary

A terminal command was executed to list recent junk and spam emails from iCloud and Gmail accounts using the himalaya CLI. The iCloud Junk folder returned 15 flagged messages, while the Gmail Spam output was truncated in the observation. The command ran successfully without errors.

## Facts
- Command used /opt/homebrew/bin/himalaya envelope list to query iCloud default account Junk folder and Gmail [Gmail]/Spam folder, limiting to 15 messages each
- iCloud Junk folder contained 15 flagged emails including subjects from VapoCept, Simpletoys, Trending on Nextdoor, Heather GOP Polling, and others dated 2026-12-21 to 2026-12-22
- Gmail Spam folder output was truncated but included messages from Atlassian and others
- Command completed successfully with status ok, duration 2003ms, no error message
- Task ID: cron:4146a8cc1cca:e0944cc3249b45048cf2ef67c5710852

## Concepts
- himalaya email CLI
- junk/spam folder listing
- terminal command execution

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
