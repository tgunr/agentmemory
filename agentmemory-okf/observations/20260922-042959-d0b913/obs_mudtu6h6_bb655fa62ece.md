---
type: CommandRun
title: Inspected app/Cargo.toml bin targets and bundle metadata
description: openwarp repository, macOS app packaging configuration
resource: agentmemory://observation/obs_mudtu6h6_bb655fa62ece
tags: ["Cargo.toml [[bin]] targets", "macOS bundle metadata [package.metadata.bundle.bin]", "Sentry xcframework linking", "feature-gated binary (preview_channel)", "commandrun"]
timestamp: 2026-09-23T08:14:17.416871+00:00
source: agentmemory
session_id: 20260922_042959_d0b913
importance: 5
confidence: 1
---
# Summary

Executed a terminal command to inspect the binary targets and macOS bundle metadata in app/Cargo.toml for the openwarp project. The output reveals six bin targets with distinct bundle identifiers for OSS, Stable, Preview, Dev, and Local variants, along with bundle configuration including categories, copyright, resources, icons, and Sentry framework references for macOS builds.

## Facts
- Six [[bin]] targets defined in app/Cargo.toml lines 20-48: warp-oss, warp, integration, stable, dev, preview
- preview bin requires feature flag \"preview_channel\"; integration/bin are test=false
- Bundle metadata blocks present for warp-oss, stable, preview, dev, and warp binaries
- Bundle identifiers: dev.warp.WarpOss, dev.warp.Warp-Stable, dev.warp.Warp-Preview, dev.warp.Warp-Dev, dev.warp.Warp-Local
- Copyright: © 2025, Denver Technologies, Inc; category: public.app-category.developer-tools
- stable, preview, dev bundles reference Sentry xcframeworks; warp bundle has no osx_frameworks or icon specified
- warp-oss bundle includes icon paths for PNG and ICO assets

## Concepts
- Cargo.toml [[bin]] targets
- macOS bundle metadata [package.metadata.bundle.bin]
- Sentry xcframework linking
- feature-gated binary (preview_channel)

## Files
- `/Users/davec/Work/openwarp/app/Cargo.toml`

_Importance: 5 · Confidence: 1_
