---
type: file_edit
title: Patched kilo-usage-api.md with launchd troubleshooting and TUI status bar docs
description: Post-tool-call observation of a patch to provider catalog reference docs
resource: agentmemory://observation/obs_munyo88b_6da8bdac7672
tags: ["launchd LaunchAgent", "TUI status bar", "usage contract", "hermes-agent", "Swift NSStatusItem", "file_edit"]
timestamp: 2026-09-30T10:27:19.591901+00:00
source: agentmemory
session_id: 20260930_051512_f7ea36
importance: 5
confidence: 1
---
# Summary

A patch updated the Kilo usage API reference doc. It added launchd disable/detection troubleshooting for the Swift NSStatusItem menu bar meter and documented the new TUI status bar `providerUsage` segment, including its width threshold, config key, and the hermes-agent commit that introduced it.

## Facts
- Added GOTCHA: if KiloUsageBar meter vanishes, launchd likely disabled it; check via `launchctl print-disabled gui/$(id -u)`; plain bootstrap fails "Input/output error"; fix is `launchctl enable gui/$(id -u)/com.davec.kilousagebar` then bootstrap.
- Added TUI status bar section: `_get_usage` attaches `provider_usage`/`provider_usage_url` per Usage contract for Kilo sessions; `appChrome.tsx` renders `providerUsage` segment (w≥92, `display.status_bar.fields` key `provider_usage`).
- TUI change is in hermes-agent `main` commit f591ff4500; a running TUI picks it up on next launch after bundle rebuild.
- File modified: `/Users/davec/.hermes/skills/research/provider-catalogs/references/kilo-usage-api.md`
- Lint skipped: no linter for .md files

## Concepts
- launchd LaunchAgent
- TUI status bar
- usage contract
- hermes-agent
- Swift NSStatusItem

## Files
- `/Users/davec/.hermes/skills/research/provider-catalogs/references/kilo-usage-api.md`

_Importance: 5 · Confidence: 1_
