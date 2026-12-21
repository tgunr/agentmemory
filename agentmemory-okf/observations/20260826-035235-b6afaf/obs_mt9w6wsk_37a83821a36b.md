---
type: FileRead
title: Read Hermes config.yaml lines 602-631
description: /Users/davec/.hermes/profiles/ollama/config.yaml
resource: agentmemory://observation/obs_mt9w6wsk_37a83821a36b
tags: ["Hermes profile configuration", "LLM model switching hooks", "security settings", "tq_switch.sh", "fileread"]
timestamp: 2026-08-26T09:29:23.585661+00:00
source: agentmemory
session_id: 20260826_035235_b6afaf
importance: 3
confidence: 1
---
# Summary

Read a section of the Hermes profile config.yaml showing exec hooks for model swapping and TurboQuant switching, plus security settings. This reveals how the user's Hermes environment is configured to manage LLM models and safety controls.

## Facts
- File has 1031 total lines and is 26328 bytes; read showed lines 602-631
- llamacpp-swap hook runs bash ~/.hermes/scripts/swap-llamacpp-model.sh
- tq14, tq27, and /tq08 hooks run tq_switch.sh with arguments 14, 27, and 8 respectively
- tq08-stop hook runs tq_switch.sh stop
- reset hook runs hermes session reset
- hooks_auto_accept is false
- Security section: allow_private_urls false, redact_secrets true, tirith_enabled true, tirith_path tirith, tirith_timeout 5, tirith_fail_open true, website_blocklist disabled

## Concepts
- Hermes profile configuration
- LLM model switching hooks
- security settings
- tq_switch.sh

## Files
- `/Users/davec/.hermes/profiles/ollama/config.yaml`

_Importance: 3 · Confidence: 1_
