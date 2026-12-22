---
type: Error
title: Memory write blocked: threat pattern match on hermes config content
description: post_tool_call hook, memory action "add" rejected by security filter
resource: agentmemory://observation/obs_mtg07cyx_7b383a00a8f2
tags: ["memory write blocking", "threat pattern detection", "hermes config resolution", "prompt injection prevention", "HERMES_HOME environment variable", "error"]
timestamp: 2026-08-30T16:08:20.068690+00:00
source: agentmemory
session_id: 20260830_105235_9cc2d6
importance: 5
confidence: 1
---
# Summary

A memory write operation was rejected by the security system because the content matched the 'hermes_config_mod' threat pattern. The content described Hermes configuration resolution paths and warned about silent no-ops when HERMES_HOME points to root instead of profiles. This indicates the system treats detailed config path information as potentially sensitive for prompt injection or exfiltration.

## Facts
- Memory "add" action was blocked because content matched threat pattern 'hermes_config_mod'
- Blocked content described Hermes config loading via get_hermes_home()/config.yaml and profile isolation via HERMES_HOME
- Error message: content is injected into system prompt and must not contain injection or exfiltration payloads
- Reference to autonomous-ai-agents/optimize + classify/apply_classify.py scripts fixed in 2026-08 using _hermes_home.py wrapper
- Fix exists only in local skill tree, not upstream; may be overwritten by skill sync

## Concepts
- memory write blocking
- threat pattern detection
- hermes config resolution
- prompt injection prevention
- HERMES_HOME environment variable

## Files
- `hermes_cli.config.get_config_path`
- `classify/scripts/_hermes_home.py`
- `classify/apply_classify.py`

_Importance: 5 · Confidence: 1_
