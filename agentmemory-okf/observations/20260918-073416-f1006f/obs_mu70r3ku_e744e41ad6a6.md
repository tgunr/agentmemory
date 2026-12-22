---
type: Error
title: skill_manage patch batch failed — file not found
description: references/okf-mirror.md missing during OKF mirror architecture documentation update
resource: agentmemory://observation/obs_mu70r3ku_e744e41ad6a6
tags: ["skill_manage batch", "OKF mirror", "split-run architecture", "SMB mount performance penalty", "file not found error", "git scoped add/status", "error"]
timestamp: 2026-09-18T13:53:27.770724+00:00
source: agentmemory
session_id: 20260918_073416_f1006f
importance: 4
confidence: 1
---
# Summary

A skill_manage batch attempted to patch references/okf-mirror.md with three operations documenting the OKF mirror migration from single-host to split-run architecture (mini exports over SSH, pve builds/commits/pushes). The batch failed immediately because references/okf-mirror.md was not found, triggering a full rollback of all changes before any were applied.

## Facts
- Tool: skill_manage with 3 patch operations targeting references/okf-mirror.md
- Error: File not found: references/okf-mirror.md — batch aborted, all touched skills rolled back
- Failed index: 0, completed before failure: 0
- Operation 1 updated the mirror script/table to document mini → pve.local split-run architecture (export vs transform→commit→push)
- Operation 2 marked the pre-2026-09-18 single-host version as superseded, preserved as mirror-okf.sh.orig-mini-local.bak
- Operation 3 documented the 2026-09-18 split-run relocation due to SMB small-file penalty (162 ms/file shell / 438 ms/file Python on mini SMB vs ~0.2 ms/file on pve local)
- Measured new pipeline: 22 s wall for full export + transfer + 37k-file build + commit + push
- Documented pitfalls: mktemp X's must be trailing on BSD/macOS; scope git commands to bundle with -- . to avoid parent repo mode-only diffs

## Concepts
- skill_manage batch
- OKF mirror
- split-run architecture
- SMB mount performance penalty
- file not found error
- git scoped add/status

## Files
- `references/okf-mirror.md`

_Importance: 4 · Confidence: 1_
