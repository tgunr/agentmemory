---
type: discovery
title: Double-quoting bug in skill command argument substitution
description: Config command template has literal quotes around $1, causing nested quoting when shlex.quote is applied
resource: agentmemory://observation/obs_mt4cayy7_35ee9c450318
tags: ["command parsing", "shlex quoting", "skill command substitution", "discovery"]
timestamp: 2026-08-22T12:13:49.804208+00:00
source: agentmemory
session_id: 20260822_064529_ad7c65
importance: 7
confidence: 1
---
# Summary

Simulated the process_command parsing flow to verify argument extraction. Parsing itself works, but the config command template includes literal double quotes around $1. When the substitution applies shlex.quote (which wraps in single quotes), the result has nested quotes, breaking the shell invocation. This is the root cause of the reported issue.

## Facts
- Command '/optimize hermes update show warnings, should i be concerned?' parses correctly: base_cmd='/optimize', user_args='hermes update show warnings, should i be concerned?'
- Config template: python3 ~/.hermes/skills/autonomous-ai-agents/classify/scripts/optimize.py "$1"
- Replacing $1 with shlex.quote(user_args) yields: python3 ... optimize.py "'hermes update show warnings, should i be concerned?'" — double-wrapped quotes
- The literal double quotes in the config template conflict with shlex.quote's single-quote wrapping

## Concepts
- command parsing
- shlex quoting
- skill command substitution

## Files
- `~/.hermes/skills/autonomous-ai-agents/classify/scripts/optimize.py`

_Importance: 7 · Confidence: 1_
