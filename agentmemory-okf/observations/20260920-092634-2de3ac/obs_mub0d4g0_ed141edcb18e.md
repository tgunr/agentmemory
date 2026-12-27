---
type: CommandRun
title: macOS codesigning identities and Xcode team inspection
description: Ran security find-identity and defaults read for Xcode provisioning teams
resource: agentmemory://observation/obs_mub0d4g0_ed141edcb18e
tags: ["codesigning", "Xcode provisioning teams", "keychain identities", "commandrun"]
timestamp: 2026-09-21T08:53:40.414008+00:00
source: agentmemory
session_id: 20260920_092634_2de3ac
importance: 3
confidence: 0.9
---
# Summary

Inspected available code signing identities in the macOS keychain and Xcode's stored provisioning teams to determine signing configuration. Both a Developer ID and an Apple Development identity exist for the same individual, with a matching Xcode team record present.

## Facts
- 2 valid codesigning identities found in keychain: Developer ID Application (SHA1 719BE53BF56BDE02ED04931890D75CF74E9E9E12, team BG856GB4D8) and Apple Development (SHA1 B44C9C4DAB40663C19DF5BE0313B2F8178F415E6, team D8BD4M78SW), both for David Carlton
- Xcode com.apple.dt.Xcode IDEProvisioningTeamByIdentifier records one team: BG856GB4D8, name "David Carlton", type Individual, isFreeProvisioningTeam = 0

## Concepts
- codesigning
- Xcode provisioning teams
- keychain identities

## Files
- `com.apple.dt.Xcode IDEProvisioningTeamByIdentifier`

_Importance: 3 · Confidence: 0.9_
