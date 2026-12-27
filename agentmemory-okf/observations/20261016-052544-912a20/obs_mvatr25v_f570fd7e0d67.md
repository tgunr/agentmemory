---
type: Search
title: Kilo Desktop launch hang search returns kilocode GitHub issues
description: Searched GitHub issues for Kilo-Org/kilocode about desktop Configuring hang
resource: agentmemory://observation/obs_mvatr25v_f570fd7e0d67
tags: ["GitHub issues", "kilo-config skill", "kilo.jsonc configuration", "Kilo Desktop", "Kilo-Org/kilocode", "search"]
timestamp: 2026-10-16T10:28:15.662113+00:00
source: agentmemory
session_id: 20261016_052544_912a20
importance: 3
confidence: 1
---
# Summary

Searched GitHub issues and documentation for Kilo Desktop launch hanging on "Configuring" screen. Results returned several kilocode CLI issues including drive mount permission errors, kilo-config skill rendering problems, and config propagation bugs, but no exact match for the Desktop Configuring hang. Related issues involve kilo.jsonc vs kilo.json file resolution and agent.steps configuration.

## Facts
- Search query: "Kilo Desktop launch hangs \"Configuring\" github issue Kilo-Org"
- Found issue #15108: Windows drive B: volume mount causes bundled CLI exit before startup with EPERM error opening B:\locales\en_US.json
- Found issue #8932: kilo-config skill rendering issue, incorrectly looks for kilo.json instead of kilo.jsonc
- Found issue #10566: Maximum Steps Reached triggers prematurely despite steps: 500 config; agent.code.steps in kilo.jsonc may not propagate to agent.steps at prompt.ts:1630
- Found troubleshooting docs at kilo.ai/docs/code-with-ai/gastown/troubleshooting for container not starting
- Issue #8938 (Kilo Configuration Skill missing) resolved via #8919
- No direct match found for Kilo Desktop hanging on "Configuring" screen in search results

## Concepts
- GitHub issues
- kilo-config skill
- kilo.jsonc configuration
- Kilo Desktop
- Kilo-Org/kilocode

## Files
- `https://github.com/Kilo-Org/kilocode/issues`
- `https://github.com/Kilo-Org/kilocode/issues/8932`
- `https://github.com/Kilo-Org/kilocode/issues/10566`
- `https://kilo.ai/docs/code-with-ai/gastown/troubleshooting`

_Importance: 3 · Confidence: 1_
