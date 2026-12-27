---
type: discovery
title: hermes-ui skill viewed for adding UI/readouts to Hermes clients
description: skill_view returned capability documentation for hermes-ui
resource: agentmemory://observation/obs_mu9oo5rv_d5fbe06c0d65
tags: ["Hermes desktop plugin architecture", "TUI gateway payload and status bar segments", "pyenv Python version management", "asar repacking avoidance", "discovery"]
timestamp: 2026-09-20T10:38:33.786952+00:00
source: agentmemory
session_id: 20260920_051335_c648af
importance: 5
confidence: 1
---
# Summary

Viewed the hermes-ui skill document, which defines two doors for adding UI/data readouts to Hermes clients: a live-rescanned desktop plugin for the desktop app and a Python field plus TUI segment for status bar/gateway payloads. The skill lays out standing rules for visibility gating, API avoidance, payload producer behavior, Python version handling via pyenv, and verification steps for both surfaces.

## Facts
- Skill name: hermes-ui; description: "Use when adding UI or readouts to Hermes desktop/TUI."
- Skill path: software-development/hermes-ui/SKILL.md; directory: /Users/davec/.hermes/skills/software-development/hermes-ui
- Desktop surface: runtime plugin dropped in ~/.hermes/desktop-plugins/<id>/plugin.js, live-rescanned into the running app, no rebuild needed
- TUI surface: Python field in tui_gateway plus segment in ui-tui; bundle rebuild via dist/entry.js auto-rebuilds on next launch
- Never repack the desktop asar for small UI additions like status-bar chips; reserve asar rebuild for core renderer code unreachable by the plugin API
- Visibility gates must use the surface's own session state (desktop host.state.*; TUI server-side provider match), never a field of the data feed being displayed
- UI code must not re-call provider APIs; readouts flow from local feed/status JSON or gateway payload with zero LLM tokens
- Payload producers omit the key when no data and wrap optional readouts in try/suppress so a status readout never breaks usage reporting
- Hermes repo Python is not system python3; prefix repo scripts and pytest with PYENV_VERSION=3.13.2 pyenv exec python3
- Verification: desktop plugin via cp plugin.js /tmp/check.mjs && node --check /tmp/check.mjs; TUI via typecheck + status-rule vitest + contract staleness pytest
- Linked references: references/desktop-plugins.md and references/tui-gateway-changes.md
- readiness_status: available

## Concepts
- Hermes desktop plugin architecture
- TUI gateway payload and status bar segments
- pyenv Python version management
- asar repacking avoidance

## Files
- `software-development/hermes-ui/SKILL.md`
- `/Users/davec/.hermes/skills/software-development/hermes-ui/SKILL.md`

_Importance: 5 · Confidence: 1_
