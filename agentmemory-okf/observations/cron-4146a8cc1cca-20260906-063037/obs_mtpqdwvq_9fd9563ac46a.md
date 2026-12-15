---
type: CommandRun
title: List Himalaya email envelopes
description: Querying email envelopes for 2026-09-06 using himalaya CLI
resource: agentmemory://observation/obs_mtpqdwvq_9fd9563ac46a
tags: ["IMAP protocol", "email envelope", "himalaya CLI", "security alert", "GitHub Personal Access Token", "commandrun"]
timestamp: 2026-09-06T11:31:11.400654+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260906_063037
importance: 3
confidence: 1
---
# Summary

The user executed a command to list email envelopes for the current date via the himalaya CLI. The output displays several emails, including a security-related notification from GitHub regarding a leaked Personal Access Token.

## Facts
- Command used: himalaya envelope list --account default date 2026-09-06
- Three emails retrieved: ID 112078 (Quora Digest), ID 112077 (GitHub), ID 112076 (Quora Digest)
- Email 112077 subject: "[GitHub] GitHub Personal Access Token found in commit"
- IMAP client warnings encountered regarding missing text and HIGHESTMODSEQ responses

## Concepts
- IMAP protocol
- email envelope
- himalaya CLI
- security alert
- GitHub Personal Access Token

## Files
- `none`

_Importance: 3 · Confidence: 1_
