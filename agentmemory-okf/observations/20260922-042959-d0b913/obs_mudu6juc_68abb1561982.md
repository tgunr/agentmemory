---
type: CommandRun
title: Inspected macOS bundle script for OpenWarp build process
description: Ran sed and grep on /Users/davec/Work/openwarp/script/macos/bundle via hermes_tools.terminal
resource: agentmemory://observation/obs_mudu6juc_68abb1561982
tags: ["macOS app bundling", "codesigning and notarization", "release channels", "OSS channel build", "commandrun"]
timestamp: 2026-09-23T08:23:54.608017+00:00
source: agentmemory
session_id: 20260922_042959_d0b913
importance: 5
confidence: 1
---
# Summary

Read the head of the macOS bundle script and searched for oss/channel references to understand the build and release channel logic. The script handles codesigning, notarization, and channel-specific binary naming, with the OSS channel producing warp-oss/warposs artifacts without Sentry.

## Facts
- Script path: /Users/davec/Work/openwarp/script/macos/bundle
- Bash script bundles the app/CLI for distribution: cargo build, keychain creation, codesigning, optional dmg creation, Apple notarization (async polling), and stapling
- Three passwords read from GCP Secret Manager or env when codesigning: WARP_NOTARIZATION_PASSWORD, WARP_DEVELOPER_ID_CERT_PASSWORD, WARP_CODESIGN_KEYCHAIN_PASSWORD
- Exports MACOSX_DEPLOYMENT_TARGET="10.14", kept in sync with .cargo/config.toml
- RELEASE_CHANNEL defaults to "dev"; supported values: local, dev, preview, stable, oss
- OSS channel sets WARP_BIN="warp-oss", WARP_SCHEME_NAME="warposs", and drops the cocoa_sentry feature
- OSS TUI binary named warp-tui-oss; other channels use warp-tui-$RELEASE_CHANNEL
- Script invokes script/prepare_bundled_resources and script/compile_icon with $RELEASE_CHANNEL

## Concepts
- macOS app bundling
- codesigning and notarization
- release channels
- OSS channel build

## Files
- `/Users/davec/Work/openwarp/script/macos/bundle`

_Importance: 5 · Confidence: 1_
