---
type: CommandRun
title: Search email envelopes for deadline
description: Running himalaya CLI to find specific email messages
resource: agentmemory://observation/obs_mxopqkt1_558414967bca
tags: ["email search", "CLI", "himalaya", "commandrun"]
timestamp: 2026-12-15T13:04:05.845670+00:00
source: agentmemory
session_id: local-7b11e82527e3642aabbe6040ef16e72cc9032cccc896075bacbfd0df6e45c892
importance: 3
confidence: 1
---
# Summary

The user searched for emails containing the term "body deadline" using the himalaya CLI. Two relevant email envelopes were identified, both related to "Hermes Agent".

## Facts
- Command executed: /opt/homebrew/bin/himalaya envelope search --account gmail --page-size 50 "body deadline"
- Found two matching email IDs: 114507 and 114506
- Both emails have the subject "Re: Hermes Agent" and are from davec@mac.com
- Emails were received on 2026-12-15

## Concepts
- email search
- CLI
- himalaya

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
