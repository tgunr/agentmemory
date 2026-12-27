---
type: FileRead
title: Read hermes ollama config.yaml lines 600-629
description: /Users/davec/.hermes/profiles/ollama/config.yaml
resource: agentmemory://observation/obs_mt9wlahi_3744c8ae8e43
tags: ["hermes config", "ollama profile", "yaml configuration", "command hooks", "security settings", "fileread"]
timestamp: 2026-08-26T09:40:34.512418+00:00
source: agentmemory
session_id: 20260826_035235_b6afaf
importance: 3
confidence: 1
---
# Summary

Read lines 600-629 of the hermes ollama config.yaml file. The content reveals command execution hooks for model switching scripts and session reset, plus security configuration including tirith settings and redaction flags. The file is 1031 lines total and the read was truncated, with a hint to continue at offset 630.

## Facts
- File path: /Users/davec/.hermes/profiles/ollama/config.yaml
- Total lines: 1031, file size: 26328 bytes
- Read offset=600, limit=30, showing lines 600-629
- Contains exec hooks: llamacpp-swap, tq14, tq27, /tq08, tq08-stop, reset
- Security settings: hooks_auto_accept=false, redact_secrets=true, tirith_enabled=true, tirith_fail_open=true, website_blocklist.enabled=false
- Output truncated; hint suggests offset=630 to continue reading

## Concepts
- hermes config
- ollama profile
- yaml configuration
- command hooks
- security settings

## Files
- `/Users/davec/.hermes/profiles/ollama/config.yaml`

_Importance: 3 · Confidence: 1_
