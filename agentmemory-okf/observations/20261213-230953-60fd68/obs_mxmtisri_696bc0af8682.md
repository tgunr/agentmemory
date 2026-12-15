---
type: discovery
title: Hermes UI extension patterns and rules
description: Review of hermes-ui skill documentation
resource: agentmemory://observation/obs_mxmtisri_696bc0af8682
tags: ["runtime plugin", "TUI gateway payload", "live-rescan", "session state gating", "environment prefixing", "discovery"]
timestamp: 2026-12-14T05:14:29.022934+00:00
source: agentmemory
session_id: 20261213_230953_60fd68
importance: 7
confidence: 1
---
# Summary

Discovered the architectural patterns for adding UI/readouts to Hermes via the hermes-ui skill. The documentation defines strict protocols for desktop plugins vs TUI gateway changes, including specific environment setup requirements for Node and Python.

## Facts
- UI additions are split into two paths: Desktop runtime plugins (no rebuild needed) and TUI gateway payloads (requires bundle rebuild).
- Desktop plugins are loaded from `~/.hermes/desktop-plugins/<id>/plugin.js` via live-rescan.
- TUI changes require a Python field in `tui_gateway` and a segment in `ui-tui` (rebuilds `dist/entry.js`).
- Desktop environment requires specific node path prefixing: `export PATH="/Users/davec/.hermes/tools/node-26.7.0-darwin-arm64/bin:$PATH"`.
- Python environment requires `PYENV_VERSION=3.13.2 pyenv exec python3` as the repo pins 3.11 but system/Xcode versions are incompatible.
- UI visibility must be gated on surface session state, not on the data feed itself.

## Concepts
- runtime plugin
- TUI gateway payload
- live-rescan
- session state gating
- environment prefixing

## Files
- `software-development/hermes-ui/SKILL.md`
- `references/tui-gateway-changes.md`
- `references/desktop-plugins.md`

_Importance: 7 · Confidence: 1_
