---
type: Search
title: Found process_manage tool for background terminal process management
description: Tool search for process manage poll wait background terminal
resource: agentmemory://observation/obs_muwe6c93_d5d95018f2ac
tags: ["process management", "background terminal processes", "process_manage", "search"]
timestamp: 2026-10-06T08:03:28.259697+00:00
source: agentmemory
session_id: 20261006_023315_8272d4
importance: 4
confidence: 1
---
# Summary

A tool search for "process manage poll wait background terminal" discovered the process_manage tool from the terminal plugin source. This tool provides lifecycle management for background terminal processes, including polling, waiting, killing, and writing input. It distinguishes between submit (appends Enter for answering prompts) and write (sends raw bytes without newline), with results retrievable by session_id for up to 7 days.

## Facts
- Tool search returned process_manage plugin tool from source_name "terminal"
- Actions: poll (status + new output), log (full output, paged), wait (block until exit or timeout), write (raw bytes, no newline), submit (appends Enter for prompts), close (EOF stdin), kill (terminate)
- Completed results retrievable by session_id when resuming conversation, up to 7 days, newest 64 results per profile, rolling output tail

## Concepts
- process management
- background terminal processes
- process_manage

_Importance: 4 · Confidence: 1_
