---
type: CommandRun
title: Extracted macOS code-signing identity helper functions
description: grep on hermes_cli/main_desktop.py lines 620-654
resource: agentmemory://observation/obs_mxmb1i12_8c50643d94ba
tags: ["macOS code signing", "TCC grants", "Designated Requirement", "ad-hoc signing", "commandrun"]
timestamp: 2026-12-13T20:37:08.870945+00:00
source: agentmemory
session_id: local-3b6be42298d0bc4bc12206b293fef43f92a43a66ef16eb8a081974e3b9b6b3c5
importance: 5
confidence: 1
---
# Summary

A terminal grep extracted three macOS code-signing helper functions from hermes_cli/main_desktop.py. The primary function loads a persistent signing identity from desktop config to anchor the Designated Requirement and keep TCC grants stable across rebuilds, defaulting to ad-hoc signing when unset. Related functions verify signatures and summarize bundle signing info without raising exceptions.

## Facts
- _desktop_macos_local_signing_identity() at line 620 reads desktop.macos_signing_identity from config and returns None on non-darwin platforms
- Unset identity falls back to ad-hoc signing; load errors print a warning and return None
- _codesign_verify() wraps subprocess.run with codesign --verify --deep --strict
- _macos_signature_summary() extracts {team, identifier, verified} from a .app bundle and never raises
- Command exit code was 0 with no error

## Concepts
- macOS code signing
- TCC grants
- Designated Requirement
- ad-hoc signing

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/main_desktop.py`

_Importance: 5 · Confidence: 1_
