---
type: CommandRun
title: Check environment dependencies and docker usage
description: Audit system binaries and script references
resource: agentmemory://observation/obs_mxoqd1c9_8605d44da421
tags: ["dependency audit", "environment setup", "homebrew", "docker usage", "commandrun"]
timestamp: 2026-12-15T13:21:33.705626+00:00
source: agentmemory
session_id: local-3792dd23d4773196901026ae79abb3ef416041ad6e2f83dc71e31d196dbaf395
importance: 4
confidence: 1
---
# Summary

The user ran a comprehensive check of required system dependencies via Homebrew and verified the presence of cloud and container tools. The audit revealed that shellcheck and docker are missing, despite docker being referenced in several project scripts.

## Facts
- jq 1.8.2, sentry-cli 3.8.0, clang-format 23.1.1, create-dmg 1.3.0, multitime 1.5, pkgconf 3.0.7, llvm 23.1.1, protobuf 36.1, git-lfs 3.8.0 are installed via brew.
- shellcheck is NOT INSTALLED.
- PowerShell 7.6.6 and Google Cloud SDK 566.0.0 are available.
- docker is MISSING.
- Docker is referenced in script/test_factory_files_skill.py, script/macos/bootstrap, script/push-dev-image, and script/update_plist.

## Concepts
- dependency audit
- environment setup
- homebrew
- docker usage

## Files
- `script/test_factory_files_skill.py`
- `script/macos/bootstrap`
- `script/push-dev-image`
- `script/update_plist`

_Importance: 4 · Confidence: 1_
