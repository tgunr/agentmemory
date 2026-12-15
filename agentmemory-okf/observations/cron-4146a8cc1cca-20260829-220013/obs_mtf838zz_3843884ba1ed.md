---
type: CommandRun
title: List email envelopes via himalaya
description: Using himalaya CLI to fetch recent email envelopes
resource: agentmemory://observation/obs_mtf838zz_3843884ba1ed
tags: ["CLI email client", "himalaya", "JSON output", "CI/CD notifications", "commandrun"]
timestamp: 2026-08-30T03:01:19.051108+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260829_220013
importance: 2
confidence: 1
---
# Summary

The user executed a terminal command to list email envelopes in JSON format using the himalaya CLI. This provided a snapshot of recent communications, including GitHub CI/CD failure alerts for the hermes-agent repository.

## Facts
- Command executed: himalaya envelope list --account default -o json
- Retrieved 10 recent email envelopes
- Recent subjects include GitHub notifications for 'hermes-agent' failures and various Quora/Taskade newsletters
- The command used a retry loop to handle potential empty output

## Concepts
- CLI email client
- himalaya
- JSON output
- CI/CD notifications

_Importance: 2 · Confidence: 1_
