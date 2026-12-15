---
type: CommandRun
title: List email envelopes using himalaya
description: Querying default and gmail accounts for recent messages
resource: agentmemory://observation/obs_mxo59nmc_ba4587bd01c8
tags: ["CLI email client", "himalaya", "email envelope", "JSON output", "commandrun"]
timestamp: 2026-12-15T03:31:04.020268+00:00
source: agentmemory
session_id: local-3474361ed012272fc210e0098f3c63035e0f3cc55463a3bf81276fab3a9a3adc
importance: 3
confidence: 1
---
# Summary

The user executed a terminal command to list the most recent email envelopes from two different mail accounts using the himalaya CLI. This provides a high-level overview of recent message subjects, senders, and IDs.

## Facts
- Command used: himalaya --account [account] --json envelope list
- Retrieved recent envelopes from 'default' and 'gmail' accounts
- Recent subjects include: 'See the latest from the topics and members you follow!', '(1 new result) milling machine', and 'The Daily Ground Dec 14th'
- Output was truncated using head -c 6000 for brevity

## Concepts
- CLI email client
- himalaya
- email envelope
- JSON output

_Importance: 3 · Confidence: 1_
