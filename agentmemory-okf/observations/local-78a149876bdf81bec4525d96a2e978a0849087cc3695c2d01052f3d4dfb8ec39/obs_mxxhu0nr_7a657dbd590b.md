---
type: CommandRun
title: Swift keychain ACL probe executed successfully
description: Ran keychain_acl_probe.swift in Hermes develop cache scratch directory
resource: agentmemory://observation/obs_mxxhu0nr_7a657dbd590b
tags: ["macOS Keychain", "SecAccessCreate", "SecItemAdd", "signature ACL", "commandrun"]
timestamp: 2026-12-21T16:32:45.015891+00:00
source: agentmemory
session_id: local-78a149876bdf81bec4525d96a2e978a0849087cc3695c2d01052f3d4dfb8ec39
importance: 5
confidence: 1
---
# Summary

A Swift script probed macOS Keychain ACL behavior by creating a SecAccess object and adding/copying/deleting a keychain item with a signature ACL. All Sec* calls returned status 0, confirming that keychain items can carry signature-based ACLs in this environment.

## Facts
- Command: swift keychain_acl_probe.swift (filtered, tail 10 lines)
- SecAccessCreate returned 0 (success)
- SecItemAdd with ACL returned 0 — items can carry the signature ACL
- SecItemCopyMatching: 0 probe; delete: 0
- Exit code 0, no error, duration 1603ms
- Working directory: /Users/davec/.hermes/profiles/develop/cache/scratch

## Concepts
- macOS Keychain
- SecAccessCreate
- SecItemAdd
- signature ACL

## Files
- `/Users/davec/.hermes/profiles/develop/cache/scratch/keychain_acl_probe.swift`

_Importance: 5 · Confidence: 1_
