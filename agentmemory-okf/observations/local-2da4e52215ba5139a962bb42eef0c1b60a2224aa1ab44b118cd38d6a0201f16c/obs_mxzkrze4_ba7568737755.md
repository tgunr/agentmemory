---
type: CommandRun
title: List Junk folder emails via himalaya CLI
description: Ran himalaya envelope list for account default, Junk mailbox, page size 10
resource: agentmemory://observation/obs_mxzkrze4_ba7568737755
tags: ["himalaya CLI email client", "Junk folder email listing", "junk mail", "commandrun"]
timestamp: 2026-12-23T03:30:41.260259+00:00
source: agentmemory
session_id: local-2da4e52215ba5139a962bb42eef0c1b60a2224aa1ab44b118cd38d6a0201f16c
importance: 3
confidence: 1
---
# Summary

A terminal command used the himalaya CLI to list 10 messages from the Junk folder of the default email account. The output shows recent junk emails from various senders including retailers and newsletters, all flagged as junk. The command succeeded with no errors.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --account default -m Junk --page-size 10
- 10 emails retrieved from Junk folder, all marked with * flag
- Email IDs range from 267721 to 267730
- Dates span 2026-12-22 to 2026-12-23
- Senders include Polymaker, VEVOR Home Store, History Facts, Temu, Fabletics, Omaha Steaks, and others
- Command completed successfully (exit_code 0, duration 969ms)

## Concepts
- himalaya CLI email client
- Junk folder email listing
- junk mail

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
