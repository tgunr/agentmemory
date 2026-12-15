---
type: CommandRun
title: List recent Himalaya email envelopes
description: Retrieving email metadata using himalaya cli and jq
resource: agentmemory://observation/obs_mtemnw8b_7d73d19450dc
tags: ["CLI email client", "JSON parsing", "himalaya cli", "commandrun"]
timestamp: 2026-08-29T17:01:30.724820+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260829_120002
importance: 3
confidence: 1
---
# Summary

The user executed a shell command to list recent emails via the Himalaya CLI. The command parsed the JSON output with jq to provide a tab-separated summary of recent communications.

## Facts
- Found 10 email envelopes since 2026-08-22
- Command used: himalaya envelope list --account default
- Output includes ID, sender, subject, and date
- Notable emails from: Kilo (substack), Quora, GitHub (tgunr/hermes-agent), Taskade, Ollama, Ground News, and Netdata Cloud

## Concepts
- CLI email client
- JSON parsing
- himalaya cli

## Files
- `/tmp/hermes-mail.json`

_Importance: 3 · Confidence: 1_
