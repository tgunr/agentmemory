---
type: CommandRun
title: Check Amazon access and orders CLI help and environment
description: Verified available commands, options, kill switch env, and Chromium profiles
resource: agentmemory://observation/obs_my1ecfor_204f462f0a6d
tags: ["CLI tooling", "Amazon order history", "browser profile", "commandrun"]
timestamp: 2026-12-24T10:06:10.539225+00:00
source: agentmemory
session_id: local-eb8f12f6fa29ba9d6cc517e2964a872e37a9173d94930bbe7bcc0ef13a2d9a18
importance: 2
confidence: 1
---
# Summary

The help output confirms the installed Amazon access tooling and its read-only order-history interface, including available flags. The environment check shows the disable kill switch is not active and both Chrome and Chromium profile directories exist.

## Facts
- amazon-access supports init, login, logout, revoke, panic, preview, confirm, place, ledger, audit-verify, replay, and orders subcommands
- amazon-orders supports list and details subcommands with --config, --home, --region, --json, --headless, and --dump-html options
- AMAZON_ACCESS_DISABLE is empty/unset
- Google Chrome profile exists at /Users/davec/Library/Application Support/Google/Chrome
- Chromium profile exists at /Users/davec/Library/Application Support/Chromium

## Concepts
- CLI tooling
- Amazon order history
- browser profile

_Importance: 2 · Confidence: 1_
