---
type: CommandRun
title: Search email envelopes
description: Using himalaya CLI to find recent messages
resource: agentmemory://observation/obs_mxot8tth_95958d4dd98f
tags: ["CLI email client", "himalaya", "security alerts", "envelope search", "commandrun"]
timestamp: 2026-12-15T14:42:16.181638+00:00
source: agentmemory
session_id: local-6b21ec2c0ca65d8aff6f1f94b012137f37099f27b5f33e493efee258f4293e06
importance: 3
confidence: 1
---
# Summary

The user executed a terminal command to search for email envelopes via the himalaya CLI. The output provides a list of recent emails, including critical security alerts and financial updates, which may be relevant for monitoring repository security and account activity.

## Facts
- Command used: /opt/homebrew/bin/himalaya envelope search --account default 'after 2026-12-14'
- Results include security alerts from GitGuardian (Secret detected in tgunr/agentmemory) and Hugging Face (token expired)
- Results include financial notifications from USAA
- Results include news items from The 713 Evening, Ground News, and others

## Concepts
- CLI email client
- himalaya
- security alerts
- envelope search

## Files
- `tgunr/agentmemory`

_Importance: 3 · Confidence: 1_
