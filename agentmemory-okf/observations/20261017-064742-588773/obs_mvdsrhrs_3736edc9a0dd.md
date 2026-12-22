---
type: CommandRun
title: Remote ZFS snapshot batch destruction failed
description: SSH chain local -> pve.root -> syncoid.polymicro.net targeting pool data1/dataset data1/sources
resource: agentmemory://observation/obs_mvdsrhrs_3736edc9a0dd
tags: ["ZFS snapshot management", "SSH command chaining", "batch deletion", "DNS resolution failure", "commandrun"]
timestamp: 2026-10-18T12:23:54.806355+00:00
source: agentmemory
session_id: 20261017_064742_588773
importance: 5
confidence: 1
---
# Summary

An SSH command was executed to remotely destroy ZFS snapshots in batches on syncoid.polymicro.net, but it failed because bash was not available on the intermediate host and the target hostname could not be resolved. No snapshots were destroyed.

## Facts
- Command run via terminal tool with 120s timeout in /Users/davec/.hermes/profiles/systems/workspace/pveroot
- Intended to destroy ZFS snapshots under data1/sources in batches of 8, excluding autosnap_2026-05-31_04:03:29
- First failure: sh: bash: not found (remote shell lacks bash)
- Second failure: ssh: Could not resolve hostname syncoid.polymicro.net: Address family for hostname not supported (DNS resolution failure)
- Exit code 255; remaining count and pool free checks also failed due to DNS resolution

## Concepts
- ZFS snapshot management
- SSH command chaining
- batch deletion
- DNS resolution failure

## Files
- `/Users/davec/.hermes/profiles/systems/workspace/pveroot`

_Importance: 5 · Confidence: 1_
