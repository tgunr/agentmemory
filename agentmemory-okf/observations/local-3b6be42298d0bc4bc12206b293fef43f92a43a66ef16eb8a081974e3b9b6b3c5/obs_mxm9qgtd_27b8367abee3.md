---
type: Search
title: Found macos_signing_identity config references across Hermes CLI
description: grep for macos_signing_identity in hermes-agent project
resource: agentmemory://observation/obs_mxm9qgtd_27b8367abee3
tags: ["macos_signing_identity", "code signing", "TCC (Transparency Consent Control)", "keychain", "search"]
timestamp: 2026-12-13T20:00:34.465949+00:00
source: agentmemory
session_id: local-3b6be42298d0bc4bc12206b293fef43f92a43a66ef16eb8a081974e3b9b6b3c5
importance: 5
confidence: 1
---
# Summary

A grep search located all occurrences of the desktop.macos_signing_identity configuration key across the Hermes CLI codebase. The key is used for persistent code-signing identity on macOS, with logic for loading from config, warning on missing values, setting via TCC re-signing tool, and a default empty string. References span main_desktop.py, main_desktop_tcc.py, config_defaults.py, gui.py, and test files.

## Facts
- Command searched .py and .ts files in ~/.hermes/hermes-agent, excluding node_modules and /release/
- References found in hermes_cli/main_desktop.py (lines 621, 630, 636, 699, 830, 895) for config loading and warnings
- References found in hermes_cli/main_desktop_tcc.py (lines 106, 146, 147, 149) for TCC re-signing and set_config_value
- Default value "" defined in hermes_cli/config_defaults.py line 2595
- Reference in hermes_cli/subcommands/gui.py line 48 about login keychain
- Test reference in tests/hermes_cli/test_gui_command.py line 949 about SSH keychain lock failover
- Duplicate copies exist in .kilo/worktrees/foil-mailman/ worktree

## Concepts
- macos_signing_identity
- code signing
- TCC (Transparency Consent Control)
- keychain

## Files
- `~/.hermes/hermes-agent/hermes_cli/main_desktop.py`
- `~/.hermes/hermes-agent/hermes_cli/main_desktop_tcc.py`
- `~/.hermes/hermes-agent/hermes_cli/config_defaults.py`
- `~/.hermes/hermes-agent/hermes_cli/subcommands/gui.py`
- `~/.hermes/hermes-agent/tests/hermes_cli/test_gui_command.py`

_Importance: 5 · Confidence: 1_
