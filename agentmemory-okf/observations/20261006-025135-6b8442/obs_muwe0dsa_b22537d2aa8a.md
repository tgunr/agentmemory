---
type: discovery
title: Investigate SOUL.md profile loading and injection logic
description: Verifying HERMES_HOME and prompt builder context file handling
resource: agentmemory://observation/obs_muwe0dsa_b22537d2aa8a
tags: ["SOUL.md", "profile management", "context injection", "prompt engineering", "HERMES_HOME", "discovery"]
timestamp: 2026-10-06T07:58:50.312405+00:00
source: agentmemory
session_id: 20261006_025135_6b8442
importance: 6
confidence: 1
---
# Summary

The user investigated how SOUL.md files are resolved across different profiles and how the prompt builder handles them. The investigation revealed that SOUL.md is a key identity component located in the HERMES_HOME, with specific security scanning logic applied based on whether it is user-authored or profile-distributed.

## Facts
- HERMES_HOME is set to /Users/davec/.hermes
- get_hermes_home() returns /Users/davec/.hermes
- A SOUL.md file exists in ~/.hermes/profiles/worker/
- prompt_builder.py treats user-authored SOUL.md (in HERMES_HOME) as a warning-only scan, while distribution-owned SOUL.md is handled differently
- There is a known issue (#50233) where ContextVar might fall back to the launch home and load the wrong profile's SOUL.md

## Concepts
- SOUL.md
- profile management
- context injection
- prompt engineering
- HERMES_HOME

## Files
- `~/.hermes/profiles/worker/SOUL.md`
- `/Users/davec/.hermes/hermes-agent/agent/prompt_builder.py`

_Importance: 6 · Confidence: 1_
