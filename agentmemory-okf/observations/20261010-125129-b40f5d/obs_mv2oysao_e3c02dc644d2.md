---
type: discovery
title: Skill Discovery: hermes-ui
description: Documentation for Hermes UI/TUI surface extensions
resource: agentmemory://observation/obs_mv2oysao_e3c02dc644d2
tags: ["runtime plugin", "TUI gateway payload", "desktop plugin contract", "environment prefixing", "asar rebuild", "discovery"]
timestamp: 2026-10-10T17:52:08.632651+00:00
source: agentmemory
session_id: 20261010_125129_b40f5d
importance: 7
confidence: 1
---
# Summary

Discovered the hermes-ui skill documentation which outlines the two primary methods for extending the Hermes UI (Desktop plugins vs. TUI gateway payloads). It provides critical environment configuration details for Node.js and Python to ensure correct execution of builds and tests.

## Facts
- Desktop UI additions use runtime plugins in `~/.hermes/desktop-plugins/<id>/plugin.js` (no rebuild needed).
- TUI UI additions require a Python field in `tui_gateway` and a segment in `ui-tui` (requires bundle rebuild).
- Desktop node environment requires manual PATH prefixing: `/Users/davec/.hermes/tools/node-26.7.0-darwin-arm64/bin`.
- Python environment requires `PYENV_VERSION=3.13.2 pyenv exec python3` to avoid Xcode default python.
- UI code must not re-call provider APIs; use local feeds/status JSON to avoid LLM token usage.
- Status bar chips/small additions should never trigger an asar rebuild if the plugin API suffices.

## Concepts
- runtime plugin
- TUI gateway payload
- desktop plugin contract
- environment prefixing
- asar rebuild

## Files
- `software-development/hermes-ui/SKILL.md`
- `references/desktop-plugins.md`
- `references/tui-gateway-changes.md`

_Importance: 7 · Confidence: 1_
