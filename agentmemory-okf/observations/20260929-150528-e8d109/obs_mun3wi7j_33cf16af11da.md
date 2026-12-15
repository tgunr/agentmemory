---
type: discovery
title: Hermes UI Skill Documentation
description: Overview of UI/TUI extension methods for Hermes
resource: agentmemory://observation/obs_mun3wi7j_33cf16af11da
tags: ["runtime plugins", "TUI gateway payload", "desktop asar", "ESM verification", "pyenv management", "discovery"]
timestamp: 2026-09-29T20:05:57.673139+00:00
source: agentmemory
session_id: 20260929_150528_e8d109
importance: 7
confidence: 1
---
# Summary

Discovered the hermes-ui skill documentation which outlines two distinct paths for adding UI elements to Hermes: live-reloading desktop plugins and TUI gateway payloads. The documentation provides critical constraints regarding state gating, avoiding LLM token usage in UI code, and specific Python environment configurations.

## Facts
- Desktop UI extensions are added via runtime plugins in `~/.hermes/desktop-plugins/<id>/plugin.js` (no rebuild needed).
- TUI extensions require a Python field in `tui_gateway` and a segment in `ui-tui` (requires bundle rebuild).
- Avoid repacking the desktop asar for small UI additions; use the plugin door instead.
- UI code must not re-call provider APIs; use local feeds or gateway payloads to avoid LLM token costs.
- Python environment requirement: Use `PYENV_VERSION=3.13.2 pyenv exec python3` for repo scripts and pytest.
- Desktop plugin verification: use `node --check` on a copied file to support ESM.

## Concepts
- runtime plugins
- TUI gateway payload
- desktop asar
- ESM verification
- pyenv management

## Files
- `software-development/hermes-ui/SKILL.md`
- `references/desktop-plugins.md`
- `references/tui-gateway-changes.md`

_Importance: 7 · Confidence: 1_
