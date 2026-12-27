---
type: CommandRun
title: Searched persona and system_prompt config references
description: grep on hermes_cli/config.py and ~/.hermes/config.yaml
resource: agentmemory://observation/obs_muwdrqt4_51aff7605ab4
tags: ["personality system", "system prompt resolution", "config.yaml", "commandrun"]
timestamp: 2026-10-06T07:52:07.285990+00:00
source: agentmemory
session_id: 20261006_025135_6b8442
importance: 5
confidence: 1
---
# Summary

Ran a grep to locate system_prompt, persona, and instructions references in the Hermes CLI config. Results show personality/overlay semantics are owned by hermes_cli.personality, with config.py re-exporting render_personality_prompt and resolve_ephemeral_system_prompt. The user config (~/.hermes/config.yaml) sets personality: concise with an empty persona_prompt_file.

## Facts
- hermes_cli/config.py line 605-610 re-exports render_personality_prompt and resolve_ephemeral_system_prompt from hermes_cli.personality with back-compat comment
- config.py lines 3020-3025 display active personality via active_personality_name(config) or config display personality
- config.py line 3201 lists "personalities" among config sections
- ~/.hermes/config.yaml line 16 has personalities section; line 275 sets personality: concise; line 1159 has persona_prompt_file: ""
- config.yaml line 25 verbose: false; line 255 background_process_notifications: concise

## Concepts
- personality system
- system prompt resolution
- config.yaml

## Files
- `hermes_cli/config.py`
- `~/.hermes/config.yaml`

_Importance: 5 · Confidence: 1_
