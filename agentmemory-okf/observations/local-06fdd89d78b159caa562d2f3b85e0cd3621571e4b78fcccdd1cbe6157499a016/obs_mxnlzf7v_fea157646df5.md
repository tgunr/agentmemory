---
type: CommandRun
title: Inspect Hermes App Bundle Metadata
description: Checking installation stamps and code signature for the macOS desktop application
resource: agentmemory://observation/obs_mxnlzf7v_fea157646df5
tags: ["macOS app bundle", "codesign", "arm64 architecture", "app metadata inspection", "commandrun"]
timestamp: 2026-12-14T18:31:13.867736+00:00
source: agentmemory
session_id: local-06fdd89d78b159caa562d2f3b85e0cd3621571e4b78fcccdd1cbe6157499a016
importance: 4
confidence: 1
---
# Summary

The command inspected the build and installation metadata of the Hermes macOS application. It verified the code signature, identifier, and architecture to ensure the correct build version is present and validly signed.

## Facts
- App Path: /Users/davec/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app
- Identifier: com.nousresearch.hermes
- Architecture: arm64 (Mach-O thin)
- TeamIdentifier: BG856GB4D8
- Signed Time: Dec 14, 2026 at 12:20:44
- Found install stamp at: Contents/Resources/install-stamp.json

## Concepts
- macOS app bundle
- codesign
- arm64 architecture
- app metadata inspection

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app/Contents/Resources/install-stamp.json`

_Importance: 4 · Confidence: 1_
