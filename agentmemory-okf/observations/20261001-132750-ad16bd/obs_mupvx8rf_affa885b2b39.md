---
type: CommandRun
title: Inspected profile.yaml schema and raw profile files
description: Read read_profile_meta function and default/develop profile.yaml contents
resource: agentmemory://observation/obs_mupvx8rf_affa885b2b39
tags: ["profile.yaml configuration schema", "profile meta parsing", "hermes-bots ui_meta", "commandrun"]
timestamp: 2026-10-01T18:45:53.689345+00:00
source: agentmemory
session_id: 20261001_132750_ad16bd
importance: 5
confidence: 1
---
# Summary

A terminal command inspected the profile metadata reading logic and the raw profile.yaml files for the default and develop profiles. This revealed the supported configuration keys and current values, showing that default has a description and auto-description enabled while develop only has a chat timestamp in ui_meta.

## Facts
- Supported profile.yaml keys parsed by read_profile_meta: description, description_auto, display_name, previous_names, role, ui_meta.hermes-bots.title, ui_meta.hermes-bots.chat
- Function source located at ~/.hermes/hermes-agent/hermes_cli/profiles.py
- default profile.yaml contains: ui_meta.hermes-bots.chat (timestamp), description, description_auto: true
- develop profile.yaml contains: ui_meta.hermes-bots.chat (timestamp) only
- read_profile_meta never raises on corrupt/unreadable files; returns empty defaults

## Concepts
- profile.yaml configuration schema
- profile meta parsing
- hermes-bots ui_meta

## Files
- `~/.hermes/hermes-agent/hermes_cli/profiles.py`
- `~/.hermes/profiles/default/profile.yaml`
- `~/.hermes/profiles/develop/profile.yaml`

_Importance: 5 · Confidence: 1_
