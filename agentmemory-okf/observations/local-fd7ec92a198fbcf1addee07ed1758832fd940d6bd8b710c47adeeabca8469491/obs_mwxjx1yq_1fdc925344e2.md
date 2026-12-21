---
type: CommandRun
title: Hermes macOS arm64 packaging completed
description: Packaging the desktop app with electron-builder produced a signed macOS bundle and skipped notarization.
resource: agentmemory://observation/obs_mwxjx1yq_1fdc925344e2
tags: ["electron-builder", "macOS packaging", "code signing", "notarization", "app.asar", "pnpm", "Electron 44", "Hermes desktop app", "commandrun"]
timestamp: 2026-11-26T12:51:23.570739+00:00
source: agentmemory
session_id: local-fd7ec92a198fbcf1addee07ed1758832fd940d6bd8b710c47adeeabca8469491
importance: 5
confidence: 1
---
# Summary

The desktop packaging command completed successfully and produced a signed arm64 Hermes.app bundle. Notarization was skipped due to missing Apple API credentials, so the build succeeded but is not notarized. This confirms the local packaging pipeline works through the post-pack verification stage, while distribution still requires separate notarization setup.

## Facts
- Ran npm run pack in /Users/davec/.hermes/hermes-agent/apps/desktop; exit code 0 after 25226 ms.
- electron-builder 27.0.0-alpha.6 packed Electron 44.10.2 for darwin arm64 using pnpm workspace detection and the app directory /Users/davec/.hermes/hermes-agent/apps/desktop.
- Build scripts patched the Electron macOS binary and ran electron-builder with --dir --publish never; a stale unpacked dir under release/mac-arm64 was removed before staging.
- Output bundle is at /Users/davec/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app, with app.asar under Contents/Resources/app.asar; backend readiness parser was verified after pack.
- Custom distribution signing used identity Developer ID Application: David Carlton (BG856GB4D8) with identity hash 719BE53BF56BDE02ED04931890D75CF74E9E9E12.
- macOS notarization was skipped because APPLE_API_KEY, APPLE_API_KEY_ID, and APPLE_API_ISSUER were not fully configured.

## Concepts
- electron-builder
- macOS packaging
- code signing
- notarization
- app.asar
- pnpm
- Electron 44
- Hermes desktop app

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/electron-builder.config.cjs`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/release/mac-arm64`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app/Contents/Resources/app.asar`

_Importance: 5 · Confidence: 1_
