---
type: CommandRun
title: List email envelopes via Himalaya
description: Querying the INBOX using himalaya CLI
resource: agentmemory://observation/obs_mxo21pvh_16feedfa0655
tags: ["email envelope", "CLI email client", "himalaya", "JSON output", "commandrun"]
timestamp: 2026-12-15T02:00:54.845008+00:00
source: agentmemory
session_id: local-6232faa81f37de8974b46e81156d383e95bf92f424d2adb2a54621755fedb931
importance: 3
confidence: 1
---
# Summary

The user executed a terminal command to list the most recent emails in the default account's inbox using the himalaya CLI. This was done to inspect message metadata like IDs, subjects, and senders in JSON format.

## Facts
- Command used: himalaya envelope list --account default --json --page-size 30 -m INBOX
- Output captured 6 recent email envelopes in JSON format
- Recent subjects include: "The Daily Ground Dec 14th", "Houston woman deported to Nicaragua...", and "The Simplicity Update is Coming Tomorrow!"
- The command redirected errors to /tmp/hermes-verify-default.err and output to /tmp/hermes-verify-inbox-default-2000.json

## Concepts
- email envelope
- CLI email client
- himalaya
- JSON output

## Files
- `/tmp/hermes-verify-inbox-default-2000.json`
- `/tmp/hermes-verify-default.err`

_Importance: 3 · Confidence: 1_
