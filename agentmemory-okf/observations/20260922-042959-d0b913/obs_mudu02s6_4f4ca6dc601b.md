---
type: CommandRun
title: Probed OpenWarp bundle identifier configuration across project files
description: Ran grep searches in /Users/davec/Work/openwarp, wrote results to /tmp/hermes-bundle-probe.txt
resource: agentmemory://observation/obs_mudu02s6_4f4ca6dc601b
tags: ["bundle identifier", "macOS app bundling", "Cargo.toml", "OpenWarp project", "commandrun"]
timestamp: 2026-09-23T08:18:52.564058+00:00
source: agentmemory
session_id: 20260922_042959_d0b913
importance: 3
confidence: 1
---
# Summary

The agent executed a diagnostic command to investigate OpenWarp's bundle identifier setup across configuration files and build scripts. Results covering TOML, shell, JSON, plist files, the macOS bundle script, and app/Cargo.toml were consolidated into /tmp/hermes-bundle-probe.txt (34 lines) for review.

## Facts
- Working directory: /Users/davec/Work/openwarp
- Searched for "openwarp" references in *.toml, *.sh, *.json, *.plist files, excluding ./target directory
- Inspected script/macos/bundle for identity/bundle-id lines (openwarp, OpenWarp, BUNDLE_ID, CFBundleIdentifier, warp-oss, --oss, dev.warp)
- Inspected app/Cargo.toml for name, identifier, and [[bin]] entries
- All output redirected to /tmp/hermes-bundle-probe.txt containing 34 lines
- Command exit code: 0

## Concepts
- bundle identifier
- macOS app bundling
- Cargo.toml
- OpenWarp project

## Files
- `/tmp/hermes-bundle-probe.txt`
- `script/macos/bundle`
- `app/Cargo.toml`

_Importance: 3 · Confidence: 1_
