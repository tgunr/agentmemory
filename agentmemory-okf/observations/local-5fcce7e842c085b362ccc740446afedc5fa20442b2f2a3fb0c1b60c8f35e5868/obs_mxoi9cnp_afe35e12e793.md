---
type: CommandRun
title: Inspect LaunchControl Code Signature
description: Examining entitlements and code signing information for LaunchControl.app
resource: agentmemory://observation/obs_mxoi9cnp_afe35e12e793
tags: ["codesign", "app entitlements", "Mach-O universal", "code signing", "commandrun"]
timestamp: 2026-12-15T09:34:44.821934+00:00
source: agentmemory
session_id: local-5fcce7e842c085b362ccc740446afedc5fa20442b2f2a3fb0c1b60c8f35e5868
importance: 3
confidence: 1
---
# Summary

The user ran codesign commands to inspect the entitlements and signature metadata of the LaunchControl application. This reveals that the app has permissions for Apple Events automation and allows unsigned executable memory.

## Facts
- Identifier: com.soma-zone.LaunchControl
- Entitlements include com.apple.security.automation.apple-events (true) and com.apple.security.cs.allow-unsigned-executable-memory (true)
- Format: app bundle with Mach-O universal (x86_64 arm64)
- TeamIdentifier: H665B6EEXC

## Concepts
- codesign
- app entitlements
- Mach-O universal
- code signing

## Files
- `/Applications/LaunchControl.app`

_Importance: 3 · Confidence: 1_
