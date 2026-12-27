---
type: CommandRun
title: Kilo usage status checked
description: Terminal command read Kilo credit/quota status from ~/.hermes
resource: agentmemory://observation/obs_mtyesemq_14eda12c54e3
tags: ["Kilo usage tracking", "CLI usage script", "credits/quota status", "JSON status metadata", "commandrun"]
timestamp: 2026-09-12T13:16:27.787108+00:00
source: agentmemory
session_id: 20260912_071642_47f640
importance: 2
confidence: 1
---
# Summary

The agent checked Kilo usage through a terminal command in ~/.hermes and retrieved text and JSON status showing remaining credits, pass usage, and provider metadata. The command completed successfully despite security-scan warnings that were auto-approved.

## Facts
- Ran scripts/kilo_usage.py from ~/.hermes and read scripts/kilo_usage_status.txt and scripts/kilo_usage_status.json; exit code was 0.
- Text status: Kilo · $13.73 left · Pass $96.17/$68.60
- JSON status: session_id 20260912_071642_47f640, model kilo-auto/efficient, provider kilocode, provider_label Kilo, url https://app.kilo.ai/credits, display 'Kilo · $13.73 left · Pass $96.17/$68.60', updated_at 1789218987.496466.
- Security scan flagged a schemeless URL in sink context and pipe to interpreter cat | python3; the command was auto-approved by smart approval.

## Concepts
- Kilo usage tracking
- CLI usage script
- credits/quota status
- JSON status metadata

## Files
- `~/.hermes/scripts/kilo_usage.py`
- `~/.hermes/scripts/kilo_usage_status.txt`
- `~/.hermes/scripts/kilo_usage_status.json`

_Importance: 2 · Confidence: 1_
