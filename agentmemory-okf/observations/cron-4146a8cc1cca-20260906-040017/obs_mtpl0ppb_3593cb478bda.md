---
type: CommandRun
title: List Himalaya email envelopes
description: Querying email inbox for specific date using himalaya CLI
resource: agentmemory://observation/obs_mtpl0ppb_3593cb478bda
tags: ["IMAP protocol", "email envelope", "security alert", "GitHub Personal Access Token", "himalaya CLI", "commandrun"]
timestamp: 2026-09-06T09:00:57.488311+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260906_040017
importance: 7
confidence: 1
---
# Summary

The user executed a command to list email envelopes for the current date. The output reveals a critical security notification from GitHub regarding a leaked Personal Access Token, alongside some IMAP protocol warnings.

## Facts
- Command used: himalaya envelope list --account default date 2026-09-06
- Found email ID 112077: [GitHub] GitHub Personal Access Token found in commit
- Found email ID 112076: Quora Digest regarding personal story
- IMAP client warnings encountered: missing text rectification and unsolicited HIGHESTMODSEQ responses

## Concepts
- IMAP protocol
- email envelope
- security alert
- GitHub Personal Access Token
- himalaya CLI

_Importance: 7 · Confidence: 1_
