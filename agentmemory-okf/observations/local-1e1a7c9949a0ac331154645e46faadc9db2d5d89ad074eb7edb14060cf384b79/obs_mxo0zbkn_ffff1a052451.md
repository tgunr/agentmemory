---
type: CommandRun
title: List Gmail Envelopes
description: Using himalaya CLI to fetch recent email metadata
resource: agentmemory://observation/obs_mxo0zbkn_ffff1a052451
tags: ["himalaya CLI", "email envelope", "JSON output", "Gmail API", "commandrun"]
timestamp: 2026-12-15T01:31:03.383127+00:00
source: agentmemory
session_id: local-1e1a7c9949a0ac331154645e46faadc9db2d5d89ad074eb7edb14060cf384b79
importance: 2
confidence: 1
---
# Summary

The user executed a terminal command using the himalaya tool to list the most recent email envelopes from their Gmail account in JSON format. This provides a snapshot of recent incoming communications and their metadata.

## Facts
- Command executed: himalaya envelope list --account gmail --json -s 5
- Retrieved 5 recent email envelopes
- Recent subjects include: "The Daily Ground Dec 14th", "1 dead in crash in The Woodlands, MCSO says", "Is Russia about to face a defeat...", and two "Re: Hermes Agent" threads
- Recipient email for all listed messages is davec@polymicro.net

## Concepts
- himalaya CLI
- email envelope
- JSON output
- Gmail API

_Importance: 2 · Confidence: 1_
