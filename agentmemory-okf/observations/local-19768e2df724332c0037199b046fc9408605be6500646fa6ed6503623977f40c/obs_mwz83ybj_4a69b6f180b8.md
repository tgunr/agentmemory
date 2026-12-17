---
type: discovery
title: Discovering hermes-ui skill documentation
description: Retrieving UI extension guidelines for Hermes desktop and TUI
resource: agentmemory://observation/obs_mwz83ybj_4a69b6f180b8
tags: ["runtime plugin", "TUI gateway payload", "pyenv execution", "esm vs cjs node parsing", "i18n key generation", "discovery"]
timestamp: 2026-11-27T16:56:22.399016+00:00
source: agentmemory
session_id: local-19768e2df724332c0037199b046fc9408605be6500646fa6ed6503623977f40c
importance: 7
confidence: 1
---
# Summary

The agent retrieved the `hermes-ui` skill documentation, which outlines the architectural patterns for adding UI elements to both the Desktop and TUI clients. It provides critical environment setup details regarding Node.js paths and Python version management required for development.

## Facts
- Desktop UI extensions use runtime plugins in `~/.hermes/desktop-plugins/<id>/plugin.js` (no rebuild needed).
- TUI UI extensions require a Python field in `tui_gateway` and a segment in `ui-tui` (requires bundle rebuild).
- Desktop environment requires specific PATH prefix: `/Users/davec/.hermes/tools/node-26.7.0-darwin-arm64/bin`.
- Python environment requires `PYENV_VERSION=3.13.2 pyenv exec python3` to avoid system Python 3.9 limitations.
- UI code must not re-call provider APIs; readouts should use local feeds/status JSON to avoid LLM token usage.

## Concepts
- runtime plugin
- TUI gateway payload
- pyenv execution
- esm vs cjs node parsing
- i18n key generation

## Files
- `software-development/hermes-ui/SKILL.md`
- `references/desktop-plugins.md`
- `references/tui-gateway-changes.md`

_Importance: 7 · Confidence: 1_
