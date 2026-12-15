---
type: file_edit
title: Update secret-hygiene skill documentation
description: Improving triage procedures for secret scanning alerts
resource: agentmemory://observation/obs_mxo7za1p_221520b69b8c
tags: ["secret scanning", "GitGuardian", "entropy analysis", "credential rotation", "lockfile integrity hashes", "file_edit"]
timestamp: 2026-12-15T04:46:58.717548+00:00
source: agentmemory
session_id: 20260928_073419_a59040
importance: 5
confidence: 1
---
# Summary

The skill documentation for 'secret-hygiene' was updated to include a comprehensive guide on triaging high-entropy secret alerts. This helps prevent unnecessary history rewrites by distinguishing between real credentials and lockfile hashes.

## Facts
- Added detailed triage steps for GitGuardian and GitHub secret scanning alerts.
- Included specific commands for verifying commits and ancestry: `git -C <repo> show --stat <sha>` and `git merge-base --is-ancestor <sha> HEAD`.
- Identified common false positives like npm integrity hashes in lockfiles (e.g., sha512- strings).
- Outlined credential shapes to watch for: AWS AKIA, GitHub PATs, sk-, xox*, AIza, and PEM headers.

## Concepts
- secret scanning
- GitGuardian
- entropy analysis
- credential rotation
- lockfile integrity hashes

_Importance: 5 · Confidence: 1_
