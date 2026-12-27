---
type: FileRead
title: Viewed hermes-ui skill definition
description: Skill for adding UI/readouts to Hermes desktop/TUI clients
resource: agentmemory://observation/obs_munyosw2_d3d380cdd122
tags: ["desktop plugin runtime", "TUI gateway payload", "status bar readout", "live-rescan plugin", "contract staleness test", "fileread"]
timestamp: 2026-09-30T10:27:46.368738+00:00
source: agentmemory
session_id: 20260930_051512_f7ea36
importance: 5
confidence: 1
---
# Summary

The hermes-ui skill was loaded, describing two integration paths for adding UI/readouts to Hermes clients. It establishes standing rules around session-state gating, zero-token data flow, payload omission, Python version pinning, and verification commands, with deeper guidance in two reference files.

## Facts
- Skill located at /Users/davec/.hermes/skills/software-development/hermes-ui/SKILL.md
- Two doors: desktop app uses live-rescanned runtime plugin at ~/.hermes/desktop-plugins/<id>/plugin.js with no rebuild; TUI uses Python field in tui_gateway plus segment in ui-tui with bundle-only rebuild
- Never repack desktop asar for small UI additions; reserve asar rebuild for core renderer code unreachable by plugin API
- Gate readout visibility on surface's own session state (desktop host.state.*; TUI server-side provider match), never on displayed data feed field
- UI must not re-call provider APIs; meter readouts flow from local feed/status JSON or gateway payload with zero LLM tokens
- Payload producers omit key when no data and wrap optional readouts in try/suppress so status readout never breaks usage reporting
- Repo Python is not system python3; prefix scripts and pytest with PYENV_VERSION=3.13.2 pyenv exec python3
- Verification: desktop plugin via cp plugin.js /tmp/check.mjs and node --check /tmp/check.mjs; TUI via typecheck plus status-rule vitest plus contract staleness pytest
- Deep dives in references/desktop-plugins.md and references/tui-gateway-changes.md

## Concepts
- desktop plugin runtime
- TUI gateway payload
- status bar readout
- live-rescan plugin
- contract staleness test

## Files
- `/Users/davec/.hermes/skills/software-development/hermes-ui/SKILL.md`

_Importance: 5 · Confidence: 1_
