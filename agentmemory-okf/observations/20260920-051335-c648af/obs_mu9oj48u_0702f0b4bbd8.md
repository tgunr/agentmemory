---
type: CommandRun
title: Kilo usage status retrieved via SSH
description: Remote script reported token usage and status files
resource: agentmemory://observation/obs_mu9oj48u_0702f0b4bbd8
tags: ["Kilo token usage", "SSH remote command", "CLI status JSON", "kilocode provider", "commandrun"]
timestamp: 2026-09-20T10:34:38.522697+00:00
source: agentmemory
session_id: 20260920_051335_c648af
importance: 2
confidence: 1
---
# Summary

A terminal command connected to pro.local over SSH and ran Kilo's usage script. It printed usage totals plus status JSON and TXT content with exit code 0. This provides current Kilo model usage and provider/credit endpoint context.

## Facts
- SSH command to pro.local used ConnectTimeout=5 and BatchMode=yes, ran python3 ~/.hermes/scripts/kilo_usage.py, and exited 0.
- Output display was "Kilo · 54.9k in / 333 out".
- Status JSON contained session_id 20260920_052904_61b2a6, model kilo-auto/free, provider kilocode, provider_label Kilo, url https://app.kilo.ai/credits, and updated_at 1789900478.2249222.
- Status TXT mirrored the display line.

## Concepts
- Kilo token usage
- SSH remote command
- CLI status JSON
- kilocode provider

## Files
- `~/.hermes/scripts/kilo_usage.py`
- `~/.hermes/scripts/kilo_usage_status.json`
- `~/.hermes/scripts/kilo_usage_status.txt`

_Importance: 2 · Confidence: 1_
