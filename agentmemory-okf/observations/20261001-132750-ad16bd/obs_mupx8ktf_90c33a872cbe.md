---
type: FileRead
title: Read develop profile MEMORY.md and USER.md
description: Inspected Hermes develop profile memory files for user preferences and project context
resource: agentmemory://observation/obs_mupx8ktf_90c33a872cbe
tags: ["user preferences", "profile memory", "CameraGrid", "Epoxy Leveler", "CNC profile", "skill naming conventions", "pve.local", "dotfiles git repo", "fileread"]
timestamp: 2026-10-01T19:22:42.143385+00:00
source: agentmemory
session_id: 20261001_132750_ad16bd
importance: 5
confidence: 1
---
# Summary

Read the develop profile's MEMORY.md and USER.md to surface user preferences, project context (CameraGrid, Epoxy Leveler, bladder mold), tooling choices, and home organization conventions. These memory files govern how the agent should interact with this user across sessions.

## Facts
- .hermes/ and .startup/ are git repos; dotfiles symlinked into ~/.startup/ — edit ~/.startup/ path, not symlink; check git ls-files before editing; commit after
- AgentMemory uses secrets in ~/.agentmemory/.env, registers /session/start, syncs titles from state.db; skill: agentmemory-hermes-integration
- CNC profile at ~/.hermes/profiles/cnc/ — Onefinity Foreman, Redline, 2kW spindle; expert persona for feeds/speeds, CAM, G-code, resin pours
- Profile CWD auto-sync via ~/.hermes/scripts/profile_cwd_sync.sh through shell startup; fixes Hermes Desktop GUI profile-switch TERMINAL_CWD bug; re-add if wiped
- Desktop GUI bug: `hermes -p ai desktop` serves default profile; use `ai chat` TUI instead
- Home org: `projects`=maker/fab, `sources`=code/AI/scripts, `Work`=admin; Downloads→Desktop→Trash, rescue keepers only
- CameraGrid: UV-printed perforated mask for AXIS P5655-E camera array; prototype 6×4" acrylic, 0.3mm holes/0.275mm spacing, 4" standoff; 2.2 stops loss + 53px ghosts at 137.6mm tele; 1440 DPI UV printer; standalone macOS app via PyInstaller; repo ~/Camera Grid
- Epoxy Leveler: /Volumes/projects/Epoxy/Leveler; 24x36/20lb passive 3-bellows rotating bed, PETG Prusa XL; Bellofram Class 4 row X 2.25 2.06 0.94 via M&M Control; proof: 3x BP bladders B01E7PDQGS + SMC KQ2T06/BVL6 manifold; mold Ecoflex/Dragon Skin 2mm wall; Thingiverse 6819005; files HANDOFF.md, Detailed_BOM.md, housing_corrected.scad, mold_bottom/top_solid.stl, drill_template.pdf+svg
- Bladder mold: solid bottom (no cast-in port), drill 6mm after demold, epoxy push-connect, 2mm wall for Ecoflex/Dragon Skin
- Prefers PDF+SVG when generating print templates/diagrams; self-corrects phantom SKUs proactively
- User prefers MCP router, FAL over ComfyUI, Debian pve.local host + Mac client, CNC profile, SillyTavern+Ollama profile 'jo'
- Prefers clean fresh GitHub installs on pve.local over migrating bundles; 'move X to pve.local' = fresh upstream install; fix symlinks/shebangs, let user decide deletions
- Prefers class-level/umbrella names for new skills (e.g. `projects` not `cnc-projects`); narrow only when domain itself narrow; flag overlapping skills for curator consolidation
- Expects verified real SKUs/URLs and detailed BOMs; values honest sourcing, flags phantom part numbers

## Concepts
- user preferences
- profile memory
- CameraGrid
- Epoxy Leveler
- CNC profile
- skill naming conventions
- pve.local
- dotfiles git repo

## Files
- `/Users/davec/.hermes/profiles/develop/memories/MEMORY.md`
- `/Users/davec/.hermes/profiles/develop/memories/USER.md`

_Importance: 5 · Confidence: 1_
