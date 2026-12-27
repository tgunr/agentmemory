---
type: CommandRun
title: Inspected tag precedence and merge_tags implementation
description: Explored docs/CLASSIFICATION.md and imgtagplus/tags.py for tag state resolution
resource: agentmemory://observation/obs_murainb6_31b5555e5fe0
tags: ["tag state resolution", "user overrides", "merge_tags", "user_confirmed / user_override / user_unvetted", "commandrun"]
timestamp: 2026-10-02T18:22:13.119413+00:00
source: agentmemory
session_id: 20261001_234813_608314
importance: 5
confidence: 1
---
# Summary

Ran a terminal command to inspect how tag state resolution precedence works and where user overrides are handled in the codebase. The docs section header was found but the precedence list was cut off. The grep revealed merge_tags and related user override handling across multiple functions in tags.py, confirming user_confirmed, user_override, and user_unvetted as distinct tag sources.

## Facts
- Tag state resolution follows a strict precedence, strongest first (full order truncated by head -14)
- merge_tags defined at imgtagplus/tags.py:597 with user_overrides param at line 600
- Tag sources identified: user_confirmed (line 648), user_override (line 659), user_unvetted (line 670)
- Second user_overrides param at line 729; user_confirmed_axes documented line 735, user_overrides documented line 737
- Fields stored at lines 769 and 771; validation/processing at lines 834, 861-896

## Concepts
- tag state resolution
- user overrides
- merge_tags
- user_confirmed / user_override / user_unvetted

## Files
- `docs/CLASSIFICATION.md`
- `imgtagplus/tags.py`

_Importance: 5 · Confidence: 1_
