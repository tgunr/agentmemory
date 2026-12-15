---
type: CommandRun
title: Inspect Hermes.app process and signature
description: Running ps, ls, and codesign to verify application state
resource: agentmemory://observation/obs_mxnftbja_1f3edc0282d2
tags: ["macOS app bundle", "codesign", "symlink", "arm64", "commandrun"]
timestamp: 2026-12-14T15:38:31.462885+00:00
source: agentmemory
session_id: local-c42f16385ea7b8aca2700353981a217f7652d0652099c5f194770fe853b8ef3d
importance: 4
confidence: 1
---
# Summary

The agent executed a diagnostic command to check for running Hermes processes and verify the application's installation path and code signature. This confirms the application is installed via a symlink in the user's home directory and is signed by the expected team.

## Facts
- /Applications/Hermes.app is a symlink to /Users/davec/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app
- Identifier is com.nousresearch.hermes
- TeamIdentifier is BG856GB4D8
- Architecture is arm64 (mac-arm64)

## Concepts
- macOS app bundle
- codesign
- symlink
- arm64

## Files
- `/Applications/Hermes.app`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app`

_Importance: 4 · Confidence: 1_
