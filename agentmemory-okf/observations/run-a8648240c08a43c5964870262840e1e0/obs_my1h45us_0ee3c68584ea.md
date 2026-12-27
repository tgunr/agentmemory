---
type: CommandRun
title: SSH Music log diagnostics reveal XPC and CoreData errors
description: Ran log show on mini.local filtering Music process errors
resource: agentmemory://observation/obs_my1h45us_0ee3c68584ea
tags: ["macOS unified logging", "Music app diagnostics", "XPC inter-process communication errors", "CoreData NSCocoaErrorDomain Code 4099", ""Operation not permitted" permission errors", "commandrun"]
timestamp: 2026-12-24T11:23:43.396401+00:00
source: agentmemory
session_id: run_a8648240c08a43c5964870262840e1e0
importance: 4
confidence: 1
---
# Summary

A terminal command was executed over SSH on mini.local to query the last 4 hours of Music process logs for download, permission, and CoreData errors. The output revealed network socket failures ("Socket is not connected"), an XPC listener activation failure ("Operation not permitted"), and repeated NSCocoaErrorDomain Code=4099 errors where CoreData could not check in to AddressBook services (mach_error=10000003), affecting multiple AddressBook store files for user davec.

## Facts
- Terminal command executed via SSH on mini.local, tool_call_id call_1a06d0dd41dba5b8caafd700
- Task ID run_a8648240c08a43c5964870262840e1e0, duration 7750 ms, status ok, no error
- Log predicate filtered Music process for download failures, NSCocoaErrorDomain, permErr, Operation not permitted, write failures
- Network errors: nw_flow_add_write_request failures and "Socket is not connected" on connections C10 and C30
- XPC error: listener failed to activate with "Operation not permitted" (xpc_error=1)
- CoreData errors: NSCocoaErrorDomain Code=4099, connection to service invalidated, mach_error=10000003, peer may have been unloaded
- Affected AddressBook stores under /Users/davec/Library/Application Support/AddressBook/Sources/ and AddressBook-v22.abcddb

## Concepts
- macOS unified logging
- Music app diagnostics
- XPC inter-process communication errors
- CoreData NSCocoaErrorDomain Code 4099
- "Operation not permitted" permission errors

_Importance: 4 · Confidence: 1_
