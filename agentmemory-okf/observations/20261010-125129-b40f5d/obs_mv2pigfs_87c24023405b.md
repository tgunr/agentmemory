---
type: CommandRun
title: Remote inspection of Hermes desktop build
description: SSH investigation of compiled assets on 192.168.88.128
resource: agentmemory://observation/obs_mv2pigfs_87c24023405b
tags: ["macOS application bundle", "ASAR unpacking", "remote debugging", "grep search", "commandrun"]
timestamp: 2026-10-10T18:07:26.390093+00:00
source: agentmemory
session_id: 20261010_125129_b40f5d
importance: 4
confidence: 1
---
# Summary

Executed a series of remote commands via SSH to inspect the filesystem and contents of a deployed macOS Hermes desktop build. This was used to verify build times, search for specific code identifiers within the unpacked ASAR assets, and check running processes.

## Facts
- Build timestamp: Oct 4 22:25
- The string 'workspace-cwd' was found in session-ELZA6W3A.js and index-BJ03Otcy.js
- The string 'toggleSessionContext' was not found in the assets directory
- The application is located in ~/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app

## Concepts
- macOS application bundle
- ASAR unpacking
- remote debugging
- grep search

## Files
- `~/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app/Contents/Resources/app.asar.unpacked/dist/index.html`
- `~/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app/Contents/Resources/app.asar.unpacked/dist/assets/session-ELZA6W3A.js`
- `~/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app/Contents/Resources/app.asar.unpacked/dist/assets/index-BJ03Otcy.js`

_Importance: 4 · Confidence: 1_
