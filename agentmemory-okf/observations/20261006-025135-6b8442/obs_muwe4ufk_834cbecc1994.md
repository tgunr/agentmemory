---
type: discovery
title: Hermes Agent Profile and Prompt Wiring Probe
description: Investigating SOUL profiles, kanban wiring, and skill initialization scripts
resource: agentmemory://observation/obs_muwe4ufk_834cbecc1994
tags: ["SOUL profiles", "prompt engineering", "agent configuration", "skill initialization", "discovery"]
timestamp: 2026-10-06T08:02:18.508865+00:00
source: agentmemory
session_id: 20261006_025135_6b8442
importance: 5
confidence: 1
---
# Summary

The probe successfully identified the content of the agent's SOUL profiles and traced how they are loaded via `prompt_builder.py`. It also confirmed the existence of skill management scripts for the kilocode skill-creator.

## Facts
- The 'worker' and 'default' SOUL profiles contain identical instructions emphasizing brevity, directness, and avoiding filler/meta-commentary.
- The function `load_soul_md` in `prompt_builder.py` is responsible for loading these profiles and supports a `home_override` parameter.
- Skill initialization scripts are located in `/Users/davec/.hermes/skills/kilocode/skill-creator/scripts/` and include `init_skill.py`, `package_skill.py`, and `quick_validate.py`.

## Concepts
- SOUL profiles
- prompt engineering
- agent configuration
- skill initialization

## Files
- `/Users/davec/.hermes/profiles/worker/SOUL.md`
- `/Users/davec/.hermes/profiles/default/SOUL.md`
- `/Users/davec/.hermes/hermes-agent/agent/prompt_builder.py`
- `/Users/davec/.hermes/skills/kilocode/skill-creator/scripts/init_skill.py`

_Importance: 5 · Confidence: 1_
