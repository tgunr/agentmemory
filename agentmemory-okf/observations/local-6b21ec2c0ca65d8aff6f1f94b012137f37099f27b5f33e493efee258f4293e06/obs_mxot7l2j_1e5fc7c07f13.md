---
type: CommandRun
title: Himalaya CLI help documentation
description: Exploring himalaya envelope search syntax
resource: agentmemory://observation/obs_mxot7l2j_1e5fc7c07f13
tags: ["CLI help", "Query DSL", "Mailbox management", "himalaya CLI", "commandrun"]
timestamp: 2026-12-15T14:41:18.187808+00:00
source: agentmemory
session_id: local-6b21ec2c0ca65d8aff6f1f94b012137f37099f27b5f33e493efee258f4293e06
importance: 2
confidence: 1
---
# Summary

The user executed the help command for the himalaya envelope search tool. This provides the syntax for querying email envelopes using various filters like subject, body, and flags, as well as sorting capabilities.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope search --help
- Supports a shared search query DSL for envelopes regardless of backend
- Query syntax supports date, from, to, subject, body, and flag conditions
- Supports logical operators: and, or, not, and parentheses
- Supports sorting with 'order by' clause
- Options include mailbox selection, pagination, account overriding, and backend forcing

## Concepts
- CLI help
- Query DSL
- Mailbox management
- himalaya CLI

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 2 · Confidence: 1_
