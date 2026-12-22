---
type: CommandRun
title: Himalaya Gmail INBOX envelope list
description: Listed 20 emails from Gmail INBOX using himalaya CLI
resource: agentmemory://observation/obs_mxx969m8_7ee957b30ae7
tags: ["himalaya email CLI", "Gmail INBOX enumeration", "envelope list", "commandrun"]
timestamp: 2026-12-21T12:30:19.952775+00:00
source: agentmemory
session_id: local-21ae4712d2a1c058a011b9d688af2771c4db4167ff14d5b84db677712c81cb0b
importance: 3
confidence: 1
---
# Summary

Ran himalaya CLI to list the first 20 envelopes in the Gmail INBOX. The command succeeded and returned a formatted table showing email metadata including subjects, senders, dates, and sizes. Several messages are part of an ongoing "Re: Hermes Agent" conversation from davec@mac.com.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --account gmail --mailbox INBOX --page-size 20
- Tool: terminal, status: ok, duration: 805ms, no error
- Output is a table with columns: ID, FLAGS, SUBJECT, FROM, DATE, SIZE
- Multiple "Re: Hermes Agent" threads from davec@mac.com across Dec 20-21
- Other senders include Ollama, Internxt, Quora Digest, Tailscale, Nextdoor Local News, MyMiniFactory

## Concepts
- himalaya email CLI
- Gmail INBOX enumeration
- envelope list

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
