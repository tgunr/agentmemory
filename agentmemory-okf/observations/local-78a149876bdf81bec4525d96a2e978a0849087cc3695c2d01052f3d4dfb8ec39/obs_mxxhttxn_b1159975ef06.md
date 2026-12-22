---
type: file_write
title: Keychain ACL probe Swift file written
description: Scratch test for macOS Security framework signature-based ACL behavior
resource: agentmemory://observation/obs_mxxhttxn_b1159975ef06
tags: ["macOS Keychain ACL", "SecAccess signature trust", "Security framework", "Freefall keychain access", "file_write"]
timestamp: 2026-12-21T16:32:36.299347+00:00
source: agentmemory
session_id: local-78a149876bdf81bec4525d96a2e978a0849087cc3695c2d01052f3d4dfb8ec39
importance: 5
confidence: 1
---
# Summary

A Swift scratch file was created to probe macOS Keychain ACL behavior. The goal is to verify that items written with a signature-based ACL (the route Freefall uses) allow the app to access keychain items without re-prompting after a rebuild. The probe creates a temporary item, reads it back, and deletes it.

## Facts
- File written to /Users/davec/.hermes/profiles/develop/cache/scratch/keychain_acl_probe.swift (1623 bytes)
- Probe tests whether a login-keychain item can carry an ACL trusting the calling app's signature, so rebuilds don't re-prompt
- Uses SecTrustedApplicationCreateFromPath, SecAccessCreate, SecItemAdd, SecItemCopyMatching, SecItemDelete
- Adds a throwaway "freefall-acl-probe-test" item, reads it back, then deletes it

## Concepts
- macOS Keychain ACL
- SecAccess signature trust
- Security framework
- Freefall keychain access

## Files
- `/Users/davec/.hermes/profiles/develop/cache/scratch/keychain_acl_probe.swift`

_Importance: 5 · Confidence: 1_
