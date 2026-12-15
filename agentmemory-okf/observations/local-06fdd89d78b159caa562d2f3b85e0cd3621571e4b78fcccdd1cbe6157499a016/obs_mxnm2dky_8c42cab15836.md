---
type: CommandRun
title: Verify macOS App Code Signing
description: Inspecting Hermes.app signature and identity configuration
resource: agentmemory://observation/obs_mxnm2dky_8c42cab15836
tags: ["macOS code signing", "codesign", "Developer ID Application", "Mach-O arm64", "commandrun"]
timestamp: 2026-12-14T18:33:31.714301+00:00
source: agentmemory
session_id: local-06fdd89d78b159caa562d2f3b85e0cd3621571e4b78fcccdd1cbe6157499a016
importance: 5
confidence: 1
---
# Summary

The agent ran a diagnostic command sequence to verify the code signing status of the Hermes desktop application. The results confirm the app is correctly signed with the expected Developer ID Application identity found in the local config.yaml.

## Facts
- Hermes.app is located at /Users/davec/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app
- App identifier is com.nousresearch.hermes
- Code signing verification (codesign --verify) returned exit code 0 (success)
- Configured macos_signing_identity is 'Developer ID Application: David Carlton (BG856GB4D8)'
- The identity is present and valid in the system keychain

## Concepts
- macOS code signing
- codesign
- Developer ID Application
- Mach-O arm64

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app`
- `/Users/davec/.hermes/config.yaml`

_Importance: 5 · Confidence: 1_
