---
type: CommandRun
title: macOS distribution build failed during codesign of node-pty
description: npm run dist:mac in apps/desktop
resource: agentmemory://observation/obs_mtd5tap9_7a587f3354f6
tags: ["electron-builder", "macOS code signing", "codesign", "node-pty native module", "Developer ID Application", "commandrun"]
timestamp: 2026-08-28T16:22:03.111716+00:00
source: agentmemory
session_id: 20260828_103628_84228a
importance: 6
confidence: 1
---
# Summary

The macOS packaging build reached the signing stage but could not re-sign the bundled node-pty native module. The failure is specifically tied to `pty.node` under the unpacked app resources, while the configured Developer ID signing identity and entitlements were applied.

## Facts
- Command `npm run dist:mac` failed in `/Users/davec/.hermes/hermes-agent/apps/desktop`.
- Vite bundling completed, but electron-builder signing failed on `release/mac-arm64/Hermes.app/Contents/Resources/app.asar.unpacked/dist/node_modules/node-pty/prebuilds/darwin-arm64/pty.node`.
- codesign used Developer ID Application: David Carlton (BG856GB4D8), identity hash 719BE53BF56BDE02ED04931890D75CF74E9E9E12, with `--timestamp`, `--options runtime`, and `electron/entitlements.mac.inherit.plist`.
- codesign reported replacing an existing signature, then failed; npm `builder` and `dist:mac` lifecycle scripts exited nonzero.

## Concepts
- electron-builder
- macOS code signing
- codesign
- node-pty native module
- Developer ID Application

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app/Contents/Resources/app.asar.unpacked/dist/node_modules/node-pty/prebuilds/darwin-arm64/pty.node`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/electron/entitlements.mac.inherit.plist`

_Importance: 6 · Confidence: 1_
