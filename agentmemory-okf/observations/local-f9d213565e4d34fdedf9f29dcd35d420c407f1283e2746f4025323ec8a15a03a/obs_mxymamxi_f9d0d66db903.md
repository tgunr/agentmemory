---
type: CommandRun
title: Searched Hermes codebase for credentials, API keys, and .env references
description: Ran multiple grep commands via hermes_tools.terminal to locate secret/config patterns
resource: agentmemory://observation/obs_mxymamxi_f9d0d66db903
tags: ["credential masking", "dotenv loading", "environment variable configuration", "i18n translation keys", "brand icon registration", "commandrun"]
timestamp: 2026-12-22T11:25:25.014313+00:00
source: agentmemory
session_id: local-f9d213565e4d34fdedf9f29dcd35d420c407f1283e2746f4025323ec8a15a03a
importance: 5
confidence: 1
---
# Summary

Executed a Python script using hermes_tools.terminal to grep across the Hermes agent codebase for credential handling, API key references, YouTube brand integration, and .env loading patterns. The search revealed credential masking logic in config.py, an i18n key for apiKeys, a YouTube brand icon in mcp-brands.tsx, and dotenv loading plus secret redaction in main.py. This matters for understanding how secrets and configuration are managed in the Hermes CLI and desktop app.

## Facts
- config.py line 3074 contains docstring: 'Credentials are masked unless --raw or'
- i18n/en.ts line 829 defines 'apiKeys: Tools & Keys'
- mcp-brands.tsx line 101 defines youtube brand entry with SiYoutube icon and #FF0000 color
- main.py line 481-489 loads .env from ~/.hermes/.env then project root as dev fallback
- main.py line 506-511 sets HERMES_REDACT_SECRETS environment variable early
- main.py references HERMES_HOME, HERMES_TUI, HERMES_SUPERVISED_CHILD, and other env vars throughout

## Concepts
- credential masking
- dotenv loading
- environment variable configuration
- i18n translation keys
- brand icon registration

## Files
- `~/.hermes/hermes-agent/hermes_cli/config.py`
- `~/.hermes/hermes-agent/hermes_cli/main.py`
- `~/.hermes/hermes-agent/apps/desktop/src/i18n/en.ts`
- `~/.hermes/hermes-agent/apps/desktop/src/lib/mcp-brands.tsx`

_Importance: 5 · Confidence: 1_
