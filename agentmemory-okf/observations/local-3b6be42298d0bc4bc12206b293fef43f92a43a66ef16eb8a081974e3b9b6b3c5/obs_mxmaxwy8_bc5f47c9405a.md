---
type: CommandRun
title: macOS desktop relaunchable fixup completed successfully
description: Ran _desktop_macos_relaunchable_fixup on apps/desktop via hermes-cli
resource: agentmemory://observation/obs_mxmaxwy8_bc5f47c9405a
tags: ["macOS code signing", "TCC grants (Transparency, Consent, and Control)", "ad-hoc identity", "hermes-cli desktop fixup", "commandrun"]
timestamp: 2026-12-13T20:34:21.584700+00:00
source: agentmemory
session_id: local-3b6be42298d0bc4bc12206b293fef43f92a43a66ef16eb8a081974e3b9b6b3c5
importance: 5
confidence: 1
---
# Summary

A macOS desktop fixup routine was invoked to sign the desktop app with a stable ad-hoc identity and ensure TCC (Transparency, Consent, and Control) grants persist across rebuilds. The operation completed successfully with no errors, confirming the fixup is functioning as intended.

## Facts
- Command executed from /Users/davec/.hermes/hermes-agent using .venv/bin/python with timeout 300
- Called _desktop_macos_relaunchable_fixup(Path('apps/desktop')) from hermes_cli.main_desktop
- Output: macOS desktop signed with stable ad-hoc identity; TCC grants persist across rebuilds
- fixup ok: True, exit code 0, no error, duration 2929ms
- Task ID: local-3b6be42298d0bc4bc12206b293fef43f92a43a66ef16eb8a081974e3b9b6b3c5

## Concepts
- macOS code signing
- TCC grants (Transparency, Consent, and Control)
- ad-hoc identity
- hermes-cli desktop fixup

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop`
- `hermes_cli/main_desktop.py`

_Importance: 5 · Confidence: 1_
