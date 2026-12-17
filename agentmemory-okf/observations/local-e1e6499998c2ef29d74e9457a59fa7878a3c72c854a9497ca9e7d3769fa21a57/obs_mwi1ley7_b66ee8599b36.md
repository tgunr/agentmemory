---
type: discovery
title: Skill Discovery: hermes-ui
description: Guidelines for adding UI/readouts to Hermes Desktop and TUI
resource: agentmemory://observation/obs_mwi1ley7_b66ee8599b36
tags: ["runtime plugins", "TUI gateway payloads", "desktop plugin contract", "environment path configuration", "pyenv execution", "discovery"]
timestamp: 2026-11-15T16:21:54.792266+00:00
source: agentmemory
session_id: local-e1e6499998c2ef29d74e9457a59fa7878a3c72c854a9497ca9e7d3769fa21a57
importance: 7
confidence: 1
---
# Summary

The user retrieved the 'hermes-ui' skill documentation, which outlines the two primary paths for extending the Hermes UI (Desktop plugins vs. TUI gateway payloads). It also provides critical environment configuration details for Node and Python to ensure correct execution of development tools.

## Facts
- Desktop UI additions should use runtime plugins in ~/.hermes/desktop-plugins/ to avoid asar rebuilds.
- TUI UI additions require Python field in tui_gateway and a segment in ui-tui.
- Desktop environment requires manual PATH prefixing for node: /Users/davec/.hermes/tools/node-26.7.0-darwin-arm64/bin.
- Repo Python requires PYENV_VERSION=3.13.2 pyenv exec python3 due to system python limitations.
- UI code must not re-call provider APIs; it should consume local feeds or gateway payloads.

## Concepts
- runtime plugins
- TUI gateway payloads
- desktop plugin contract
- environment path configuration
- pyenv execution

## Files
- `software-development/hermes-ui/SKILL.md`
- `references/desktop-plugins.md`
- `references/tui-gateway-changes.md`

_Importance: 7 · Confidence: 1_
