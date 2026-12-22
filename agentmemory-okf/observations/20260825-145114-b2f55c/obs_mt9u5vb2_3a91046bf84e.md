---
type: FileRead
title: Read Hermes develop config.yaml lines 645-664
description: Partial read of /Users/davec/.hermes/profiles/develop/config.yaml (1028 total lines)
resource: agentmemory://observation/obs_mt9u5vb2_3a91046bf84e
tags: ["YAML configuration file", "Hermes profile configuration", "security settings", "command aliases", "fileread"]
timestamp: 2026-08-26T08:32:35.772121+00:00
source: agentmemory
session_id: 20260825_145114_b2f55c
importance: 2
confidence: 1
---
# Summary

Read lines 645-664 of the Hermes develop profile config.yaml, capturing command definitions for model switching and session reset, plus security configuration flags. The file is larger than the read window, so continuation is needed at offset 665.

## Facts
- File path: /Users/davec/.hermes/profiles/develop/config.yaml
- Total lines: 1028, file size: 25626 bytes, read was truncated
- Commands defined: llamacpp-swap (bash ~/.hermes/scripts/swap-llamacpp-model.sh), tq14 (tq_switch.sh 14), tq27 (tq_switch.sh 27), reset (hermes session reset)
- hooks_auto_accept: false
- Security settings: allow_private_urls: false, redact_secrets: true, tirith_enabled: true, tirith_path: tirith
- Next read should start at offset=665

## Concepts
- YAML configuration file
- Hermes profile configuration
- security settings
- command aliases

## Files
- `/Users/davec/.hermes/profiles/develop/config.yaml`

_Importance: 2 · Confidence: 1_
