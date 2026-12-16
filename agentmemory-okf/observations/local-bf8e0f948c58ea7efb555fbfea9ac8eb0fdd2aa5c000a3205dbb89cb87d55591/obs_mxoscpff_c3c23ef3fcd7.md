---
type: CommandRun
title: Inspect securityd logs for keychain access
description: Analyzing macOS securityd events for WarpOss keychain interaction
resource: agentmemory://observation/obs_mxoscpff_c3c23ef3fcd7
tags: ["macOS securityd", "Keychain Access Control List (ACL)", "Code Signing Integrity", "ACL partition mismatch", "commandrun"]
timestamp: 2026-12-15T14:17:17.499083+00:00
source: agentmemory
session_id: local-bf8e0f948c58ea7efb555fbfea9ac8eb0fdd2aa5c000a3205dbb89cb87d55591
importance: 5
confidence: 1
---
# Summary

The agent investigated macOS security daemon logs to trace keychain access attempts by the WarpOss application. The logs confirm successful user authorization for keychain queries, despite an integrity warning regarding an ACL partition mismatch.

## Facts
- The command killed processes 98383 and 98392 and searched securityd logs for specific keywords (warp, acl, authoriz, prompt, confirm).
- Logs show `WarpOss.app` requesting keychain access via `QueryKeychainUse::queryUser`.
- The user approved 'allow' and eventually 'always allow' for the application at `/Users/davec/Work/OpenWarp/target/debug/bundle/osx/WarpOss.app`.
- A `securityd:integrity` warning was noted regarding an `ACL partition mismatch` with client cdhash: `2ea63a259f58906141d10b2037e28cb9ae11a243`.

## Concepts
- macOS securityd
- Keychain Access Control List (ACL)
- Code Signing Integrity
- ACL partition mismatch

## Files
- `/Users/davec/Work/OpenWarp/target/debug/bundle/osx/WarpOss.app`

_Importance: 5 · Confidence: 1_
