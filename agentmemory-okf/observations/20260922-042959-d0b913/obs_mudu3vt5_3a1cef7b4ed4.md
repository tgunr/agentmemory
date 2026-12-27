---
type: FileRead
title: Read macOS bundle script from /tmp/hermes-b2.txt
description: Tool: read_file on /tmp/hermes-b2.txt
resource: agentmemory://observation/obs_mudu3vt5_3a1cef7b4ed4
tags: ["macOS codesigning and notarization", "cargo-bundle / DMG creation via hdiutil", "GCP Secret Manager secrets", "OpenWarp ビルド挙動", "fileread"]
timestamp: 2026-09-23T08:21:50.148260+00:00
source: agentmemory
session_id: 20260922_042959_d0b913
importance: 4
confidence: 1
---
# Summary

Read the macOS bundle script which documents the full distribution pipeline including codesigning, DMG creation, Apple notarization polling, and stapling. The script relies on three GCP Secret Manager passwords for signing and notarization. OpenWarp-specific build behavior is referenced in warp_core and warp_features source files.

## Facts
- File /tmp/hermes-b2.txt contains the first 80 lines of script/macos/bundle, a bash script for bundling the Warp application for macOS distribution.
- The bundling flow: cargo build, create keychain from distribution cert, codesign artifact, create DMG via hdiutil create, codesign DMG, upload to Apple for async notarization and poll, staple notarization to DMG.
- Three passwords are read from GCP Secret Manager (or env with --read-passwords-from-env): WARP_NOTARIZATION_PASSWORD, WARP_DEVELOPER_ID_CERT_PASSWORD, WARP_CODESIGN_KEYCHAIN_PASSWORD.
- MACOSX_DEPLOYMENT_TARGET is set to 10.14 and kept in sync with .cargo/config.toml.
- Architecture constants: INTEL_ARCH=x86_64 (target x86_64-apple-darwin), ARM_ARCH=aarch64 (target aarch64-apple-darwin), DEFAULT_ARCH from rustc --print cfg.
- Functions present: cleanup_dmg_files (deletes .dmg and rw.*.dmg, unmounts Warp volumes) and cleanup_codesign_keychain (started).
- OpenWarp references found in ./crates/warp_core/src/channel/state.rs:194,202 and ./crates/warp_features/src/lib.rs:678 regarding telemetry/crash reports and launch modal.

## Concepts
- macOS codesigning and notarization
- cargo-bundle / DMG creation via hdiutil
- GCP Secret Manager secrets
- OpenWarp ビルド挙動

## Files
- `/tmp/hermes-b2.txt`
- `script/macos/bundle`
- `./crates/warp_core/src/channel/state.rs`
- `./crates/warp_features/src/lib.rs`
- `.cargo/config.toml`

_Importance: 4 · Confidence: 1_
