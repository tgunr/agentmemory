---
type: CommandRun
title: Himalaya email envelope search across default and gmail accounts
description: Terminal command run via cron task, status ok
resource: agentmemory://observation/obs_my260agi_f60df0dde9d1
tags: ["himalaya", "email CLI", "envelope search", "terminal command", "commandrun"]
timestamp: 2026-12-24T23:00:33.138387+00:00
source: agentmemory
session_id: local-e224578170defd718e506661af934e80b69804df112092706ef0481950970a23
importance: 3
confidence: 1
---
# Summary

A shell loop queried the himalaya CLI email client for two accounts, retrieving envelope listings for messages since December 23, 2026 and unread messages. The command executed successfully in 3.7 seconds under a cron task, displaying formatted email metadata for the default account before truncation.

## Facts
- Tool: terminal; duration 3710ms; status ok; no error
- Task ID: cron:4146a8cc1cca:d2c25aedc1334dfe97f4ef2a16c26cba
- Command iterated accounts "default" and "gmail" using /opt/homebrew/bin/himalaya envelope search
- Searched recent emails since 2026-12-23 (limit 40) and unread/unseen emails (limit 30, not flag seen)
- Output table includes ID, FLAGS, SUBJECT, FROM, DATE, SIZE for default account; senders include Robinhood, PayPal, USAA, Apple, Uber, Polymaker, Instagram, VEVOR
- Output was truncated; gmail account results not visible in provided output

## Concepts
- himalaya
- email CLI
- envelope search
- terminal command

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
