---
type: Error
title: execute_code blocked in cron session
description: Unattended cron job attempted arbitrary Python; tool refused to run
resource: agentmemory://observation/obs_my1xffz4_57a3f4f09c32
tags: ["cron security", "execute_code approval", "unattended session restriction", "error"]
timestamp: 2026-12-24T19:00:23.584801+00:00
source: agentmemory
session_id: local-a06448ce861a45283ae46ec7c8cbd83f47a41e90e7023bdb75923b046631e455
importance: 4
confidence: 1
---
# Summary

An unattended cron session tried to run arbitrary Python via execute_code to parse cached mail files and list recent messages. The tool was blocked for safety because cron jobs lack a user to approve potentially dangerous local execution. The intended analysis did not run, so no mail data was produced.

## Facts
- Tool: execute_code, status: error, duration 27ms
- Blocked because cron runs without user approval; execute_code can bypass shell-string approval checks
- Intended code parsed /Users/davec/.hermes/cache/scratch/mail_*.txt for message rows (account, id, flags, subject, from, date)
- Code deduped by (account, message id), filtered to cutoff 2026-12-23 13:00 CST (-06:00), sorted by date, and printed recent mail
- No code executed; no tool calls made

## Concepts
- cron security
- execute_code approval
- unattended session restriction

## Files
- `/Users/davec/.hermes/cache/scratch/mail_*.txt`

_Importance: 4 · Confidence: 1_
