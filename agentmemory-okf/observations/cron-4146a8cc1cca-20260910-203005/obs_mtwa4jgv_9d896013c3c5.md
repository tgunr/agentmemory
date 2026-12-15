---
type: CommandRun
title: List recent email envelopes
description: Using himalaya CLI to retrieve email headers
resource: agentmemory://observation/obs_mtwa4jgv_9d896013c3c5
tags: ["himalaya CLI", "IMAP protocol", "email envelope", "commandrun"]
timestamp: 2026-09-11T01:30:23.500288+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260910_203005
importance: 2
confidence: 1
---
# Summary

The user executed a command to list the 50 most recent email envelopes via the himalaya CLI. This provides a snapshot of recent communications and reveals some IMAP protocol warnings during the retrieval process.

## Facts
- Command used: himalaya envelope list --account default -s 50
- Current UTC time is 2026-09-11 01:30:22
- IMAP warnings detected regarding missing text in codec and missing UNSEEN OK responses
- Recent emails include subjects regarding ChatGPT (Codex), hermes-agent failures, and Apple account security

## Concepts
- himalaya CLI
- IMAP protocol
- email envelope

_Importance: 2 · Confidence: 1_
