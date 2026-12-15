---
type: discovery
title: Skill Discovery: pa-setup
description: Inspection of personal-assistant:pa-setup skill documentation
resource: agentmemory://observation/obs_mxok2ajm_0bc8d1ad0a83
tags: ["guided setup", "profile interview", "state management", "skill discovery", "personal-assistant", "discovery"]
timestamp: 2026-12-15T10:25:14.722537+00:00
source: agentmemory
session_id: local-36e6f2236effc2b8b3bb0ea0a53effb99369b0b5bc0d08faff2e84144ae6693f
importance: 5
confidence: 1
---
# Summary

The agent inspected the 'pa-setup' skill to understand its operational logic. The skill is designed for guided user preference discovery through a structured interview process and requires specific JSON-based command patterns for recording progress and proposing changes.

## Facts
- Skill name: personal-assistant:pa-setup
- Purpose: Guided setup/review of Personal Assistant including a "grill me" profile interview.
- Rules: Ask one question per message; record answers immediately; use specific JSON actions (start, record, propose, status).
- Constraint: Never write SOUL.md, USER.md, or manual/context files before explicit apply.
- Operation pattern: All operations must use the `pa(operation="setup", data={...})` wrapper.

## Concepts
- guided setup
- profile interview
- state management
- skill discovery
- personal-assistant

## Files
- `personal-assistant:pa-setup`

_Importance: 5 · Confidence: 1_
