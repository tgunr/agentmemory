---
type: Search
title: Search for token/telegram entries in Hermes AI profile config
description: grep -n -i 'token\|telegram' ~/.hermes/profiles/ai/config.yaml
resource: agentmemory://observation/obs_mu9jghcl_cf54c3d32643
tags: ["Hermes profile configuration", "API token management", "secret masking in logs", "grep config search", "Telegram integration config", "search"]
timestamp: 2026-09-20T08:12:37.457562+00:00
source: agentmemory
session_id: 20260920_030430_a1574b
importance: 3
confidence: 1
---
# Summary

A case-insensitive grep of the Hermes AI profile config looked for token- or Telegram-related settings. Only two empty API token keys (Confluence and Jira) and a masking-policy comment were found; no Telegram configuration appears in the returned lines. The empty token values indicate those credentials are unset or stored elsewhere.

## Facts
- Command: grep -n -i 'token\|telegram' ~/.hermes/profiles/ai/config.yaml 2>/dev/null; exit code 0
- Line 363: CONFLUENCE_API_TOKEN key present with an empty value
- Line 367: JIRA_API_TOKEN key present with an empty value
- Line 447: comment stating that tokens and passwords are masked in tool output, logs, and chat
- No entries matching "telegram" were returned in the output

## Concepts
- Hermes profile configuration
- API token management
- secret masking in logs
- grep config search
- Telegram integration config

## Files
- `~/.hermes/profiles/ai/config.yaml`

_Importance: 3 · Confidence: 1_
