---
type: CommandRun
title: List email envelopes via Himalaya
description: Querying IMAP account for messages on 2026-09-06
resource: agentmemory://observation/obs_mtpo96yc_f698abcfcf65
tags: ["IMAP", "email envelope", "Personal Access Token leak", "himalaya CLI", "commandrun"]
timestamp: 2026-09-06T10:31:31.949885+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260906_053030
importance: 5
confidence: 1
---
# Summary

The user executed a command to list email envelopes for a specific date using the Himalaya CLI. The output reveals a security-relevant email from GitHub concerning a leaked Personal Access Token.

## Facts
- Command used: himalaya envelope list --account default --output json
- Retrieved two emails: one from GitHub regarding a leaked PAT, and one from Quora Digest
- GitHub email ID: 112077, Subject: [GitHub] GitHub Personal Access Token found in commit
- Quora email ID: 112076, Subject: My 19 year old daughter lived at my house...
- IMAP client warnings observed regarding missing text rectification and HIGHESTMODSEQ

## Concepts
- IMAP
- email envelope
- Personal Access Token leak
- himalaya CLI

_Importance: 5 · Confidence: 1_
