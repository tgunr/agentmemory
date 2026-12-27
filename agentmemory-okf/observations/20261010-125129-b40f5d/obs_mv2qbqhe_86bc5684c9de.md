---
type: FileRead
title: hermes-ui skill: UI/readout extension doors and standing rules
description: Read SKILL.md for the hermes-ui skill
resource: agentmemory://observation/obs_mv2qbqhe_86bc5684c9de
tags: ["desktop plugin runtime", "TUI gateway payload", "status bar readout", "live rescan", "i18n keys regeneration", "fileread"]
timestamp: 2026-10-10T18:30:12.426504+00:00
source: agentmemory
session_id: 20261010_125129_b40f5d
importance: 6
confidence: 1
---
# Summary

The skill defines two no-rebuild doors for adding UI/readouts to Hermes clients: a live-rescanned runtime plugin directory for the desktop app and a Python+TUI segment pair for the TUI/gateway. It also codifies standing rules about gating visibility on session state, never re-calling provider APIs, omitting missing data keys, and the correct PATH/Python verification commands.

## Facts
- Skill hermes-ui: use when adding UI or readouts to Hermes desktop/TUI.
- Desktop app (status bar chips, panes, menus): drop runtime plugin at ~/.hermes/desktop-plugins/<id>/plugin.js; no rebuild, dir is live-rescanned into the running app.
- TUI status bar / gateway payloads: Python field in tui_gateway + segment in ui-tui; bundle only, dist/entry.js auto-rebuilds on next launch.
- Never repack the desktop asar for small UI additions; reserve asar rebuild for core renderer code the plugin API cannot reach.
- Gate readout visibility on the surface's own session state (desktop host.state.*; TUI server-side provider match), never on a field of the displayed data feed.
- UI code must not re-call provider APIs; meter-style readouts flow from local feed/status JSON (desktop via window.hermesDesktop.readFileText) or the gateway payload, zero LLM tokens.
- Payload producers must omit the key when there is no data and wrap optional readouts in try/suppress so a status readout never breaks usage reporting.
- Desktop node_modules are installed; default PATH lacks node — prefix commands with export PATH="/Users/davec/.hermes/tools/node-26.7.0-darwin-arm64/bin:$PATH".
- Verify desktop with npm run typecheck in apps/desktop (exits 0 with no output); after i18n copy run npm run i18n:keys to regenerate tracked locales/_keys.desktop.json.
- Repo Python is not system python3 (3.9 lacks StrEnum); prefix repo scripts/pytest with PYENV_VERSION=3.13.2 pyenv exec python3.
- Verification: desktop plugin → cp plugin.js /tmp/check.mjs && node --check /tmp/check.mjs (bare node --check on .js parses CJS and rejects ESM); TUI → typecheck + status-rule vitest + contract staleness pytest.
- Deep dives: references/desktop-plugins.md (plugin contract, SDK surface, status-bar areas/order, enablement, file reads, verification) and references/tui-gateway-changes.md (payload field recipe, contract regen + staleness test, segment pattern, testing server helpers).

## Concepts
- desktop plugin runtime
- TUI gateway payload
- status bar readout
- live rescan
- i18n keys regeneration

## Files
- `SKILL.md`

_Importance: 6 · Confidence: 1_
