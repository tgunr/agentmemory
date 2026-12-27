---
type: FileRead
title: Hermes config quick commands and security settings
description: Read lines 649-688 of the Hermes YAML config
resource: agentmemory://observation/obs_mt4j0uqs_51339dd5c928
tags: ["Hermes agent configuration", "YAML quick commands", "exec command wrappers", "security policy", "Tirith", "fileread"]
timestamp: 2026-08-22T15:21:55.104507+00:00
source: agentmemory
session_id: 20260822_095657_6e74af
importance: 3
confidence: 1
---
# Summary

A configuration read exposed Hermes quick-command wrappers for session management, routing, actions, classification, and optimization, alongside security defaults. These details establish how agent commands are dispatched and what privacy and secret-redaction behavior is enabled.

## Facts
- Read /Users/davec/.hermes/config.yaml lines 649-688 of 1129 total lines; file size is 27,501 bytes and output was truncated at line 689.
- quick_commands defines session-merge and session-move using ~/.hermes/skills/autonomous-ai-agents/hermes-workspace-context/scripts/session_move.py with merge and move arguments, both type exec.
- quick_commands defines session-transfer using ~/.hermes/skills/rare/session-transfer/scripts/transfer_session.py with $1 $2 $3, type exec.
- quick_commands defines route using ~/.hermes/skills/autonomous-ai-agents/model-selection-routing/scripts/router.py with "$1", action using ~/.hermes/scripts/action.py "$1", am using ~/.hermes/scripts/am.py "$@"), classify using ~/.hermes/skills/autonomous-ai-agents/classify/scripts/classify.py "$1", and optimize using ~/.hermes/skills/autonomous-ai-agents/classify/scripts/optimize.py "$1"; all are type exec.
- hooks_auto_accept is false.
- security.allow_private_urls is false, security.redact_secrets is true, security.tirith_enabled is true, tirith_path is tirith, tirith_timeout is 5, and tirith_fail_open is true.
- The displayed config begins a website_blocklist entry after the Tirith settings.

## Concepts
- Hermes agent configuration
- YAML quick commands
- exec command wrappers
- security policy
- Tirith

## Files
- `/Users/davec/.hermes/config.yaml`

_Importance: 3 · Confidence: 1_
