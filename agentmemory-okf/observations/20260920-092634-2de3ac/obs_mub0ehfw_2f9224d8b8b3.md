---
type: CommandRun
title: Codesigning diagnostic: keychain locked / user interaction not allowed
description: Testing codesign capability in current environment
resource: agentmemory://observation/obs_mub0ehfw_2f9224d8b8b3
tags: ["codesigning", "keychain", "errSecInternalComponent", "macOS code signing", "commandrun"]
timestamp: 2026-09-21T08:54:43.910155+00:00
source: agentmemory
session_id: 20260920_092634_2de3ac
importance: 6
confidence: 1
---
# Summary

Attempted to diagnose codesigning failure. Keychain access requires user interaction which is unavailable in this environment, causing errSecInternalComponent when signing. Identities exist but cannot be used without unlocking/allowing keychain access.

## Facts
- security show-keychain-info login.keychain failed: "User interaction is not allowed"
- Two valid codesigning identities found: 719BE53BF56BDE02ED04931890D75CF74E9E9E12 "Developer ID Application: David Carlton (BG856GB4D8)" and B44C9C4DAB40663C19DF5BE0313B2F8178F415E6 "Apple Development: David Carlton (D8BD4M78SW)"
- Direct codesign of test.txt with Developer ID identity failed: errSecInternalComponent, rc=1
- Environment is non-interactive (no user interaction allowed for keychain)

## Concepts
- codesigning
- keychain
- errSecInternalComponent
- macOS code signing

_Importance: 6 · Confidence: 1_
