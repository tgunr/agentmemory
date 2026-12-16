---
type: CommandRun
title: Inspect Gmail message headers
description: Using himalaya CLI to read raw email metadata
resource: agentmemory://observation/obs_mxoxtg4e_6cd65fbe1993
tags: ["email headers", "SMTP", "himalaya CLI", "mail delivery troubleshooting", "commandrun"]
timestamp: 2026-12-15T16:50:16.670658+00:00
source: agentmemory
session_id: local-ae716b70fc8def6bb0c0ef3f2def268a365d9d198423f2641cdf13c3ea6c519f
importance: 3
confidence: 1
---
# Summary

The user executed terminal commands via the himalaya CLI to inspect the raw headers of specific Gmail messages. This was done to verify mail delivery paths and sender information for PVE.local and Mini.local tests.

## Facts
- Retrieved headers for two messages: 174526 and 174518.
- Message 174526: Subject "PVE.local mail test", from root <davec@carltontc.com> via sendmail.
- Message 174518: Subject "macOS mail test Mini.local", from davec@carltontc.com.
- SMTP transit involves pve.polymicro.net and smtp.gmail.com using TLS1_3.

## Concepts
- email headers
- SMTP
- himalaya CLI
- mail delivery troubleshooting

_Importance: 3 · Confidence: 1_
