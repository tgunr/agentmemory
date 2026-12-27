---
type: CommandRun
title: macOS code signing identity check
description: Ran security find-identity to list codesigning identities
resource: agentmemory://observation/obs_mwzft9ah_2d991521d839
tags: ["code signing identity", "macOS security", "Developer ID", "codesigning", "commandrun"]
timestamp: 2026-11-27T20:32:00.329546+00:00
source: agentmemory
session_id: local-d9aa9f5d400501c27f376ba20fde73df6413a4fdad87528ee5249e9e28c98c40
importance: 4
confidence: 1
---
# Summary

The agent executed a macOS terminal command to query available code signing identities via the security tool. The check succeeded, returning one valid Developer ID Application identity belonging to David Carlton with team ID BG856GB4D8, confirming code signing is configured on this machine.

## Facts
- Command: security find-identity -v -p codesigning 2>&1
- Exit code: 0, duration: 607ms, no error
- 1 valid identity found: Developer ID Application: David Carlton (BG856GB4D8)
- Identity hash: 719BE53BF56BDE02ED04931890D75CF74E9E9E12

## Concepts
- code signing identity
- macOS security
- Developer ID
- codesigning

_Importance: 4 · Confidence: 1_
