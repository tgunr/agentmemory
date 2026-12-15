---
type: CommandRun
title: List recent email envelopes via himalaya
description: Querying email metadata using himalaya CLI
resource: agentmemory://observation/obs_mtwrb3ez_d41397609a15
tags: ["himalaya cli", "email envelope", "command line parsing", "commandrun"]
timestamp: 2026-09-11T09:31:22.759831+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260911_043017
importance: 2
confidence: 1
---
# Summary

The user executed a command to list the most recent 20 email envelopes from the default account. The output provides a formatted overview of recent correspondence including subjects and senders.

## Facts
- Used 'himalaya envelope list' with JSON output
- Parsed output using a Python one-liner to display date, sender, and subject
- Command was flagged by security scan for piping to python3 but auto-approved
- Recent emails include GitHub notifications, Quora, Ground Newsletter, and Ollama

## Concepts
- himalaya cli
- email envelope
- command line parsing

_Importance: 2 · Confidence: 1_
