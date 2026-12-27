---
type: file_write
title: mirror-okf-remote.sh written to agentmemory-hooks
description: bash script for OKF bundle build, git commit/push on pve.local
resource: agentmemory://observation/obs_mu70gldl_cc92bb872de9
tags: ["bash scripting", "git commit and push", "OKF mirror bundle", "ZFS local dataset vs SMB file I/O", "split-run remote execution", "file_write"]
timestamp: 2026-09-18T13:45:17.621596+00:00
source: agentmemory
session_id: 20260918_073416_f1006f
importance: 6
confidence: 1
---
# Summary

A bash orchestration script was written to /Volumes/AI/agentmemory-hooks/mirror-okf-remote.sh. It runs on pve.local after mini.local streams an export JSON over SSH, transforms that JSON into an OKF markdown bundle via okf-bridge.py on local ZFS, then commits and pushes only changed files using a scoped git add to avoid unrelated parent repo diffs. It also bumps a parent superproject submodule pointer when applicable and enforces BRIDGE_FAILED / success-token output contracts for cron delivery.

## Facts
- Script written to /Volumes/AI/agentmemory-hooks/mirror-okf-remote.sh (2691 bytes, verified, dirs created)
- Script runs on pve.local as the remote half of a split-run design; export half (mirror-okf.sh) runs on mini.local
- Takes an export JSON path as argument, writes OKF markdown bundle to /beta/ai/agentmemory/agentmemory-okf
- Uses /beta/ai/agentmemory-hooks/okf-bridge.py --export --out --quiet to transform JSON into OKF bundle
- Stages with scoped `git add -A -- .` inside the bundle dir to avoid sweeping parent repo's ~2k mode-only diffs from SMB
- Commits with user hermes@local / Hermes and pushes; outputs COMMITTED_AND_PUSHED, COMMITTED_LOCAL_ONLY, or NO_CHANGES
- On hard failure prints BRIDGE_FAILED: ... and exits 1; on success prints exactly one success token optionally followed by PARENT_POINTER_BUMPED
- Bumps parent repo submodule pointer if the bundle dir lives inside a superproject working tree
- Trap removes the input JSON file on EXIT
- Local ZFS dataset at /beta/ai makes build ~0.2 ms per file vs 162-438 ms per file over SMB from mini.local

## Concepts
- bash scripting
- git commit and push
- OKF mirror bundle
- ZFS local dataset vs SMB file I/O
- split-run remote execution

## Files
- `/Volumes/AI/agentmemory-hooks/mirror-okf-remote.sh`

_Importance: 6 · Confidence: 1_
