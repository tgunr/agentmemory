---
type: CommandRun
title: List Gmail envelopes via Himalaya CLI
description: Terminal command listing 25 recent emails from Gmail account
resource: agentmemory://observation/obs_my1u7gsu_2f527fd23726
tags: ["Himalaya email CLI", "Gmail envelope listing", "terminal command execution", "commandrun"]
timestamp: 2026-12-24T17:30:12.558478+00:00
source: agentmemory
session_id: local-e1af6a60cfbf2fac1d1973281a5713bf9dc0841dc78d98af53009dd28aeb7a91
importance: 4
confidence: 1
---
# Summary

A terminal command was run to list Gmail email envelopes using the Himalaya CLI client. The command returned successfully, displaying a formatted table of 25 recent emails including subjects, senders, dates, and sizes. Notable items include multiple Hermes Agent reply threads and a Google Cloud Platform billing alert.

## Facts
- Executed command: /opt/homebrew/bin/himalaya envelope list --account gmail --page-size 25
- Command completed successfully in 1535ms with no errors
- Output table includes columns: ID, FLAGS, SUBJECT, FROM, DATE, SIZE
- Multiple "Re: Hermes Agent" threads visible from sender davec@mac.com
- Includes Google Cloud Platform billing alert for past-due account 0195AE-0A2C7D-ECD4BC

## Concepts
- Himalaya email CLI
- Gmail envelope listing
- terminal command execution

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 4 · Confidence: 1_
