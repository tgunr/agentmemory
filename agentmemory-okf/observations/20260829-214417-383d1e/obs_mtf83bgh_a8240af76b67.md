---
type: Error
title: ImportError: get_skill_bundles missing from skill_commands module
description: Attempted to import get_skill_bundles from agent.skill_commands in hermes-agent
resource: agentmemory://observation/obs_mtf83bgh_a8240af76b67
tags: ["skill commands", "skill bundles", "hermes-agent", "ImportError", "error"]
timestamp: 2026-08-30T03:01:22.237061+00:00
source: agentmemory
session_id: 20260829_214417_383d1e
importance: 5
confidence: 1
---
# Summary

A Python snippet intended to enumerate skill commands and bundles failed because get_skill_bundles does not exist in agent.skill_commands.py. get_skill_commands is available, so the module exists but lacks the bundles function. This indicates either a missing API or a version mismatch in the hermes-agent codebase.

## Facts
- Command ran from cwd /Users/davec/.hermes with hermes-agent on sys.path
- ImportError: cannot import name 'get_skill_bundles' from 'agent.skill_commands' (/Users/davec/.hermes/hermes-agent/agent/skill_commands.py)
- get_skill_commands imported successfully; only get_skill_bundles is missing
- Script checked whether classify, route, optimize are skill commands/bundles but could not complete due to the import failure
- Exit code reported as 0 despite the Python traceback

## Concepts
- skill commands
- skill bundles
- hermes-agent
- ImportError

## Files
- `/Users/davec/.hermes/hermes-agent/agent/skill_commands.py`

_Importance: 5 · Confidence: 1_
