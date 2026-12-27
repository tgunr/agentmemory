---
type: CommandRun
title: macOS codesigning identity found via security find-identity
description: Terminal query for valid Developer ID Application signing identities
resource: agentmemory://observation/obs_mxmb1c4t_b64d6c61a7b2
tags: ["macOS code signing", "Developer ID certificate", "security find-identity", "commandrun"]
timestamp: 2026-12-13T20:37:01.229895+00:00
source: agentmemory
session_id: local-3b6be42298d0bc4bc12206b293fef43f92a43a66ef16eb8a081974e3b9b6b3c5
importance: 4
confidence: 1
---
# Summary

A terminal command searched the macOS keychain for valid codesigning identities and discovered one Developer ID Application certificate belonging to David Carlton with team ID BG856GB4D8. This identity is suitable for signing macOS applications for distribution outside the Mac App Store.

## Facts
- Command: security find-identity -v -p codesigning 2&>1 | sed 's/^[[:space:]]*//'
- Found 1 valid codesigning identity: Developer ID Application: David Carlton (BG856GB4D8)
- Certificate SHA-1 hash: 719BE53BF56BDE02ED04931890D75CF74E9E9E12
- Exit code 0, no error, duration 300ms

## Concepts
- macOS code signing
- Developer ID certificate
- security find-identity

_Importance: 4 · Confidence: 1_
