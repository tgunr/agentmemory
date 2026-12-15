---
type: FileRead
title: Read canonicalSessionControls.ts
description: Examining session control logic and mutation handling
resource: agentmemory://observation/obs_mvwozld3_f23982052d5e
tags: ["CAS (Compare-And-Swap)", "Mutation Gateway", "Command Parsing", "Session Management", "RPC pattern", "fileread"]
timestamp: 2026-10-31T17:45:51.583111+00:00
source: agentmemory
session_id: local-45260ea5a0f60ca408ae8c47c8e3d918a531255a14a72fc06d8c02c6f380ae79
importance: 5
confidence: 1
---
# Summary

I read the implementation of session control logic to understand how model payloads are parsed and how mutations are tracked via CAS (Compare-And-Swap) tuples to ensure consistency during retries.

## Facts
- The file manages command parsing for canonical session controls (model, branch, compress, etc.).
- It implements a `modelPayload` parser that handles flags like --provider and --reasoning.
- Uses a `pending` WeakMap to track mutation payloads to prevent silent re-authorization at new revisions during lost replies.
- Defines `MutationSnapshot` which includes revision, execution_generation, and session_id.
- Contains logic for `readCasTuple` using `session.resume` RPC.

## Concepts
- CAS (Compare-And-Swap)
- Mutation Gateway
- Command Parsing
- Session Management
- RPC pattern

## Files
- `/Users/davec/.hermes/hermes-agent/ui-tui/src/app/slash/canonicalSessionControls.ts`

_Importance: 5 · Confidence: 1_
