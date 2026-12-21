---
type: FileRead
title: Read Hermes config.yaml lines 660-684
description: Tool definitions and security settings in .hermes config
resource: agentmemory://observation/obs_mt91ymv4_ced10922e3aa
tags: ["Hermes agent configuration", "tool definition", "security policy", "YAML config", "fileread"]
timestamp: 2026-08-25T19:23:08.989404+00:00
source: agentmemory
session_id: 20260825_141931_bb0a47
importance: 3
confidence: 1
---
# Summary

Read a section of the Hermes agent configuration file containing tool command definitions and security policy settings. The section defines executable tools for memory search, model swapping, turboquant switching, and session reset, along with security controls for URL access, secret redaction, and the Tirith safety system.

## Facts
- Read lines 660-684 of /Users/davec/.hermes/config.yaml (offset=660, limit=25)
- File has 1126 total lines, 26773 bytes, output truncated
- Tool definitions include AgentMemory search (args_hint: search|status|remember|recall|grep), llamacpp-swap, tq14, tq27, and reset commands, all type exec
- Security settings: redact_secrets true, tirith_enabled true, tirith_timeout 5, tirith_fail_open true, website_blocklist disabled, allow_private_urls false
- hooks_auto_accept: false
- Continue reading at offset=685

## Concepts
- Hermes agent configuration
- tool definition
- security policy
- YAML config

## Files
- `/Users/davec/.hermes/config.yaml`

_Importance: 3 · Confidence: 1_
