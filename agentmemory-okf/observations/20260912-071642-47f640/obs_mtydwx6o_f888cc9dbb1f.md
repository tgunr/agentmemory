---
type: FileRead
title: Read kilo_usage.py usage meter script
description: /Users/davec/.hermes/scripts/kilo_usage.py
resource: agentmemory://observation/obs_mtydwx6o_f888cc9dbb1f
tags: ["usage meter collector", "session-aware billing", "Kilo trpc API balance cache", "menu bar app status file", "per-provider labels", "fileread"]
timestamp: 2026-09-12T12:51:58.835907+00:00
source: agentmemory
session_id: 20260912_071642_47f640
importance: 4
confidence: 1
---
# Summary

Read the kilo_usage.py script which implements a usage meter for the Hermes AI coding agent. It determines the active session, checks whether the billing provider is paid Kilo or a free model, and writes a JSON/text status file for a Swift menu bar app. This reveals the per-session billing architecture and how the UI surface consumes usage data.

## Facts
- Script is a per-session aware usage meter collector for Hermes
- Detects active session from ~/.hermes/runtime/active_sessions.json or falls back to newest non-cron session in state.db
- Paid Kilo (billing_provider=kilocode) fetches live credit/pass balance from https://app.kilo.ai/api/trpc, cached for API_TTL=300 seconds
- Free models report token in/out counts instead of balance
- Writes kilo_usage_status.json and kilo_usage_status.txt consumed by a Swift menu bar app polling every 30s
- Model name is intentionally not displayed; only provider label is shown
- PROVIDER_LABELS maps billing providers (kilocode, nous, openrouter, anthropic, openai, google, groq, ollama, llamacpp, custom, moa) to human labels
- KILO_TRPC_BASE = https://app.kilo.ai/api/trpc, CREDITS_URL = https://app.kilo.ai/credits

## Concepts
- usage meter collector
- session-aware billing
- Kilo trpc API balance cache
- menu bar app status file
- per-provider labels

## Files
- `/Users/davec/.hermes/scripts/kilo_usage.py`

_Importance: 4 · Confidence: 1_
