---
type: CommandRun
title: Inspected Warp app Cargo.toml package and bundle metadata
description: Ran grep on app/Cargo.toml and AGENTS.md in /Users/davec/Work/openwarp
resource: agentmemory://observation/obs_mudttwo0_4c68d93e71ac
tags: ["Cargo.toml package metadata", "cargo bundle macOS .app bundle", "Warp terminal GUI app", "commandrun"]
timestamp: 2026-09-23T08:14:04.700006+00:00
source: agentmemory
session_id: 20260922_042959_d0b913
importance: 5
confidence: 1
---
# Summary

Ran terminal commands to inspect the Warp app's package metadata and bundle configuration. The Cargo.toml lacks a [package.metadata.bundle] section, while AGENTS.md documents cargo bundle --bin warp for the GUI app and notes the headless front-end does not produce .app bundles.

## Facts
- app/Cargo.toml [package]: authors = ["Warp Team <dev@warp.dev>"], default-run = "warp-oss", description = "The cloud-backed terminal for individuals and teams"
- [package.metadata.bundle] section is absent from app/Cargo.toml
- AGENTS.md line 10: cargo bundle --bin warp bundles the main GUI app
- AGENTS.md line 75: GUI desktop app is the app/ crate on WarpUI pixel/GPU framework, produces .app bundles
- AGENTS.md line 92: headless console front-end has no GPU/WGSL or .app bundle

## Concepts
- Cargo.toml package metadata
- cargo bundle macOS .app bundle
- Warp terminal GUI app

## Files
- `app/Cargo.toml`
- `AGENTS.md`

_Importance: 5 · Confidence: 1_
