---
type: CommandRun
title: OpenWarp settings TOML parse failed; app bundle inspected
description: Diagnostic command to find error source in OpenWar configuration
resource: agentmemory://observation/obs_mucins45_60c250a523ed
tags: ["TOML parsing", "macOS app bundle", "OpenWarp settings configuration", "commandrun"]
timestamp: 2026-09-22T10:13:36.912296+00:00
source: agentmemory
session_id: 20260922_042959_d0b913
importance: 5
confidence: 1
---
# Summary

A diagnostic command was run to inspect OpenWarp provider settings and the app bundle. The TOML settings file at ~/.openwarp/settings.toml is malformed and could not be parsed by Python 3.13's tomllib, pointing to a syntax error around line 69. The app bundle listing succeeded, confirming OpenWarp is installed as a macOS application with a standard bundle structure.

## Facts
- Python tomllib failed to parse /Users/davec/.openwarp/settings.toml with TOMLDecodeError: Invalid initial character for a key part (at line 69, column 4)
- Python interpreter: /Users/davec/.pyenv/versions/3.13.2/lib/python3.13
- OpenWarp app bundle at /Applications/OpenWarp.app/Contents/ contains _CodeSignature, Info.plist, MacOS, PlugIns, Resources
- CFBundleDisplayName = "OpenWarp"; bundle document types include Folder, Terminal shell script, Unix Executable File, Markdown File
- Git remote and log output for /Users/davec/Work/openwarp was truncated/not fully shown

## Concepts
- TOML parsing
- macOS app bundle
- OpenWarp settings configuration

## Files
- `/Users/davec/.openwarp/settings.toml`
- `/Applications/OpenWarp.app/Contents/Info.plist`

_Importance: 5 · Confidence: 1_
