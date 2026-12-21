---
type: CommandRun
title: Remote Nous token usage check via SSH
description: Ran kilo_usage.py on pve.local and printed status JSON/TXT
resource: agentmemory://observation/obs_mu9ojavb_f271a1295064
tags: ["SSH remote execution", "LLM token usage", "provider status JSON", "kilo_usage.py", "Nous provider", "commandrun"]
timestamp: 2026-09-20T10:34:47.105944+00:00
source: agentmemory
session_id: 20260920_051335_c648af
importance: 2
confidence: 1
---
# Summary

A terminal command SSHed into pve.local and ran ~/.hermes/scripts/kilo_usage.py, then printed the generated JSON and TXT status files. It reported 36.1k input and 3.7k output tokens for model meituan/longcat-2.0:free under provider Nous, with exit code 0. This confirms the remote usage/status reporting path is working.

## Facts
- SSH command to pve.local used ConnectTimeout=5 and BatchMode=yes and completed with exit_code 0.
- Remote script ~/.hermes/scripts/kilo_usage.py displayed: Nous · 36.1k in / 3.7k out.
- Status JSON reported session_id 20260920_050955_258be3, model meituan/longcat-2.0:free, provider nous, provider_label Nous, url empty, display Nous · 36.1k in / 3.7k out, and updated_at 1789900486.970222.
- Status TXT file contained the same line: Nous · 36.1k in / 3.7k out.

## Concepts
- SSH remote execution
- LLM token usage
- provider status JSON
- kilo_usage.py
- Nous provider

## Files
- `~/.hermes/scripts/kilo_usage.py`
- `~/.hermes/scripts/kilo_usage_status.json`
- `~/.hermes/scripts/kilo_usage_status.txt`

_Importance: 2 · Confidence: 1_
