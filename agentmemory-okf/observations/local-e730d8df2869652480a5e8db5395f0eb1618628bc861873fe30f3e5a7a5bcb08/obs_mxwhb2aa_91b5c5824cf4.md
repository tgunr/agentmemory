---
type: CommandRun
title: List Gmail envelopes via himalaya CLI
description: terminal command listing recent Gmail messages
resource: agentmemory://observation/obs_mxwhb2aa_91b5c5824cf4
tags: ["himalaya email CLI", "Gmail envelope listing", "terminal command execution", "commandrun"]
timestamp: 2026-12-20T23:30:14.482739+00:00
source: agentmemory
session_id: local-e730d8df2869652480a5e8db5395f0eb1618628bc861873fe30f3e5a7a5bcb08
importance: 3
confidence: 1
---
# Summary

A terminal command ran himalaya to list 15 Gmail envelopes, returning a formatted table of recent emails including Hermes Agent threads, a Kilo Code receipt, and various digests. The command completed successfully in 859ms with no errors, providing message metadata such as IDs, subjects, senders, dates, and sizes.

## Facts
- Tool: terminal, command: /opt/homebrew/bin/himalaya envelope list --account gmail --page-size 15
- Status: ok, no error, duration 859ms
- Output is a table of 15 Gmail envelopes with ID, FLAGS, SUBJECT, FROM, DATE, SIZE columns
- Sample senders include davec@mac.com (Re: Hermes Agent threads), Quora Digest, MyMiniFactory, Kilo Code, Nextdoor, History
- Task ID: cron:4146a8cc1cca:53cbdc6400894815b491008dbd1973c1

## Concepts
- himalaya email CLI
- Gmail envelope listing
- terminal command execution

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
