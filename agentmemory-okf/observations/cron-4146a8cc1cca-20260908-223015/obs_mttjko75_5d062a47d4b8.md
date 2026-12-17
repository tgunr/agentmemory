---
type: CommandRun
title: List email envelopes via Himalaya CLI
description: Inspecting email messages using the himalaya tool
resource: agentmemory://observation/obs_mttjko75_5d062a47d4b8
tags: ["CLI email client", "himalaya", "email envelope", "commandrun"]
timestamp: 2026-09-09T03:31:34.141706+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260908_223015
importance: 3
confidence: 1
---
# Summary

The user executed Himalaya CLI commands to list email envelopes, both filtered by date and as a plain list. This was done to inspect the contents and metadata of recent incoming messages.

## Facts
- Command used: himalaya envelope list --account default
- Found recent emails with IDs ranging from 112112 to 112128
- Recent subjects include technical alerts like "[tgunr/hermes-agent] Run failed"
- Email timestamps cover 2026-09-08 and 2026-09-09

## Concepts
- CLI email client
- himalaya
- email envelope

## Files
- `.github/workflows/install-e2e.yml`

_Importance: 3 · Confidence: 1_
