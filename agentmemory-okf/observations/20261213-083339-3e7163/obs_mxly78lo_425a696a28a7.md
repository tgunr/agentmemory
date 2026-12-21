---
type: FileRead
title: Read gateway runtime_ownership.py lock module
description: Read /Users/davec/.hermes/hermes-agent/gateway/runtime_ownership.py (200-byte limit)
resource: agentmemory://observation/obs_mxly78lo_425a696a28a7
tags: ["file locking", "gateway runtime lock", "stale lock cleanup", "fileread"]
timestamp: 2026-12-13T14:37:41.580256+00:00
source: agentmemory
session_id: 20261213_083339_3e7163
importance: 4
confidence: 1
---
# Summary

The agent read the gateway runtime ownership module, which manages file-lock-based profile home reservations. The code handles stale lock cleanup, lock mode tightening to 0600, and canonical path resolution, with special handling for root-left inodes from issue #42685.

## Facts
- Tool read_file called on /Users/davec/.hermes/hermes-agent/gateway/runtime_ownership.py with limit 200
- Read succeeded in 7ms, no error
- Module implements nonblocking, all-or-nothing reservations of canonical profile homes using lock inodes
- Lock inodes are never unlinked normally; stale inodes left by root-owned gateways (#42685) can be replaced once after proving unheld via read-only flock
- Defines OwnershipConflict and ReservationCancelled exceptions, canonical_home(), tighten_lock_mode(), _open_checked(), _unlink_stale_lock()
- tighten_lock_mode validates gateway.lock descriptors and chmods single-link owner-owned inodes to 0600

## Concepts
- file locking
- gateway runtime lock
- stale lock cleanup

## Files
- `/Users/davec/.hermes/hermes-agent/gateway/runtime_ownership.py`

_Importance: 4 · Confidence: 1_
