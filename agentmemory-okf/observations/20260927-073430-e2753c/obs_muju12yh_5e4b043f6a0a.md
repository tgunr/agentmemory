---
type: FileRead
title: Kilo config read: agent personas and model settings
description: /Users/davec/.config/kilo/kilo.jsonc lines 560-599 of 964
resource: agentmemory://observation/obs_muju12yh_5e4b043f6a0a
tags: ["AI agent configuration", "JSONC config", "kilo", "agent personas", "model routing", "fileread"]
timestamp: 2026-09-27T13:06:16.503385+00:00
source: agentmemory
session_id: 20260927_073430_e2753c
importance: 3
confidence: 1
---
# Summary

Read a section of the kilo AI agent configuration file showing two agent personas (test-engineer and code-reviewer) with their system prompts and permissions, plus model routing settings including a local Apple FM compaction model. The file is 964 lines and this read was truncated, with more content available from offset 600.

## Facts
- Read lines 560-599 of /Users/davec/.config/kilo/kilo.jsonc (964 total lines, 27315 bytes, truncated)
- Agent "test-engineer" has QA/testing prompt, mode primary, permissions read/allow bash/allow -edit/allow edit/deny skill/deny
- Agent "code-reviewer" has senior engineer review prompt, mode primary, permissions read/allow bash/allow edit/deny skill/deny
- Model set to kilo/kilo-auto/efficient; small_model set to kilo/kilo-auto/small
- commit_message agent configured for one-line imperative commit messages under 72 chars
- Compaction uses apple-fm/system; comment references local Apple FM launchd daemon on :8001
- Read truncated; hint suggests offset=600 to continue

## Concepts
- AI agent configuration
- JSONC config
- kilo
- agent personas
- model routing

## Files
- `/Users/davec/.config/kilo/kilo.jsonc`

_Importance: 3 · Confidence: 1_
