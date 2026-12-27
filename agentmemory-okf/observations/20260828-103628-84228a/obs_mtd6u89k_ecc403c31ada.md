---
type: file_edit
title: Patched hermes-desktop SKILL.md with gateway-switcher reference
description: skill_manage patch on the hermes-desktop skill SKILL.md
resource: agentmemory://observation/obs_mtd6u89k_ecc403c31ada
tags: ["skill documentation maintenance", "ASAR repack", "gateway switcher UI relocation", "dev-build ship path", "grep-based verification", "profile rail pulse behavior", "appearance theming", "file_edit"]
timestamp: 2026-08-28T16:50:46.229599+00:00
source: agentmemory
session_id: 20260828_103628_84228a
importance: 4
confidence: 1
---
# Summary

A skill documentation patch was applied to the hermes-desktop skill to add a reference for moving the gateway selector to a far-left pop-up, along with its dev-build ship path and verification steps. This keeps the SKILL.md pointer list complete so agents can find the relevant recipe without searching the skill manually.

## Facts
- skill_manage action=patch on skill 'hermes-desktop' succeeded with 1 replacement; result reported "Patched SKILL.md in skill 'hermes-desktop' (1 replacement)."
- The patch appended guidance to use `references/gateway-switcher-far-left.md` for relocating the gateway selector to a far-left pop-up, including the mini.local dev-build ship path and grep-based ship verification.
- Existing retained references: `references/asar-repack.md` (exact recipe), `references/profile-rail-pulse.md` (sidebar profile-rail attention/finished pulse behavior), `references/appearance-theming.md` (desktop theme/appearance system), and `scripts/probe_gateway.py` (gateway probe).
- The old_string contained only the first three references plus probe_gateway.py; the new_string added the gateway-switcher far-left doc as a new reference entry.

## Concepts
- skill documentation maintenance
- ASAR repack
- gateway switcher UI relocation
- dev-build ship path
- grep-based verification
- profile rail pulse behavior
- appearance theming

## Files
- `hermes-desktop/SKILL.md`
- `hermes-desktop/references/gateway-switcher-far-left.md`
- `hermes-desktop/scripts/probe_gateway.py`

_Importance: 4 · Confidence: 1_
