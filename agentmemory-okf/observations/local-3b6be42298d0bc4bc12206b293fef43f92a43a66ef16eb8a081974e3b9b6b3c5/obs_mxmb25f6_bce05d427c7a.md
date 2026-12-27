---
type: CommandRun
title: Code signing verification for Hermes.app
description: Ran codesign inspection and deep verification on /Applications/Hermes.app
resource: agentmemory://observation/obs_mxmb25f6_bce05d427c7a
tags: ["codesign", "macOS code signing", "Developer ID", "designated requirement", "commandrun"]
timestamp: 2026-12-13T20:37:39.186844+00:00
source: agentmemory
session_id: local-3b6be42298d0bc4bc12206b293fef43f92a43a66ef16eb8a081974e3b9b6b3c5
importance: 5
confidence: 1
---
# Summary

Inspected and verified the macOS code signature of /Applications/Hermes.app. The app is signed by David Carlton under team BG856GB4D8 with a valid Developer ID chain rooted at Apple Root CA. Deep strict verification succeeded and the designated requirement binds the app to its bundle identifier and team.

## Facts
- Bundle identifier: com.nousresearch.hermes
- Team identifier: BG856GB4D8
- Signed by: Developer ID Application: David Carlton (BG856GB4D8)
- Signature chain: Developer ID Certification Authority -> Apple Root CA
- Signature size: 4738 bytes
- Deep strict verification passed: VERIFY OK (exit code 0)
- Designated requirement enforces identifier com.nousresearch.hermes, anchor apple generic, and leaf subject.OU = BG856GB4D8

## Concepts
- codesign
- macOS code signing
- Developer ID
- designated requirement

## Files
- `/Applications/Hermes.app`

_Importance: 5 · Confidence: 1_
