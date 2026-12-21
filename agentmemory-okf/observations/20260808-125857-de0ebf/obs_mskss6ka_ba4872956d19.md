---
type: file_edit
title: Memory updated: AgentMemory, Hermes GUI bug, CameraGrid mask optics
description: Three memory entries replaced/condensed; memory at 92% capacity (2,039/2,200 chars, 8 entries)
resource: agentmemory://observation/obs_mskss6ka_ba4872956d19
tags: ["AgentMemory integration", "session registration", "Hermes profile propagation bug", "Desktop GUI vs TUI workaround", "CameraGrid mask editor", "mask optics", "ND filter grating", "entrance pupil vignetting", "file_edit"]
timestamp: 2026-08-08T19:59:43.133712+00:00
source: agentmemory
session_id: 20260808_125857_de0ebf
importance: 5
confidence: 1
---
# Summary

A memory tool call replaced three entries with condensed versions: the AgentMemory integration rules, the Hermes Desktop GUI profile-propagation bug and its TUI workaround, and the CameraGrid mask editor notes extended with mask optics regimes (fine-grid ND/grating vs coarse-grid vignetting). The update keeps the same operational facts in fewer characters because memory is near capacity at 92%.

## Facts
- AgentMemory: secrets come from ~/.agentmemory/.env, sessions register via /session/start, titles synced from state.db; rules in skill agentmemory-hermes-integration
- Hermes Desktop GUI bug: `hermes -p ai desktop` serves the `default` profile instead of the selected one; workaround is `ai chat` (TUI); documented in hermes-workspace-context skill
- CameraGrid mask editor UI: filename suffix must match the active unit (in/mm/px), compact numeric formatting for hole/spacing/margin, default image load sets image and grid size to source size, margin is an image-edge inset, grid must stay within image bounds
- CameraGrid mask optics: two regimes — fine grid (pitch << entrance pupil) acts as ND filter + grating: light loss = -log2(open_area) stops, ghost offset f·λ/p; coarse grid (pitch ≥ D_EP) is single-hole vignetting: min hole = D_EP + 2·standoff·tanθ
- Fine-grid masks must not be sized with coarse-style huge holes
- Memory usage now 92% (2,039/2,200 chars); 3 operations applied to 8 entries

## Concepts
- AgentMemory integration
- session registration
- Hermes profile propagation bug
- Desktop GUI vs TUI workaround
- CameraGrid mask editor
- mask optics
- ND filter grating
- entrance pupil vignetting
- memory compression / 内存压缩

## Files
- `~/.agentmemory/.env`
- `state.db`

_Importance: 5 · Confidence: 1_
