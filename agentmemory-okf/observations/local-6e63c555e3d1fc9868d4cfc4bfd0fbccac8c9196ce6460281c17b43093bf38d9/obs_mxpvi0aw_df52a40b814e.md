---
type: CommandRun
title: Search Gmail Envelopes
description: Using himalaya CLI to query recent email messages
resource: agentmemory://observation/obs_mxpvi0aw_df52a40b814e
tags: ["CLI email client", "himalaya", "Gmail envelope search", "commandrun"]
timestamp: 2026-12-16T08:33:09.896708+00:00
source: agentmemory
session_id: local-6e63c555e3d1fc9868d4cfc4bfd0fbccac8c9196ce6460281c17b43093bf38d9
importance: 3
confidence: 1
---
# Summary

The user searched for recent Gmail envelopes using the himalaya CLI tool, filtering for messages received after 2026-12-15 that were not sent by the cron system. The search returned two specific email envelopes for review.

## Facts
- Command executed: /opt/homebrew/bin/himalaya envelope search --account gmail --json "after 2026-12-15 and not from cron"
- Found 2 envelopes: ID 114557 (Quora Digest) and ID 114556 (Re: Hermes Agent)
- Email 114557 subject: "Why do Israeli snipers in Gaza specifically target children? How does this benefit Is...?"
- Email 114556 subject: "Re: Hermes Agent" from davec@mac.com

## Concepts
- CLI email client
- himalaya
- Gmail envelope search

_Importance: 3 · Confidence: 1_
