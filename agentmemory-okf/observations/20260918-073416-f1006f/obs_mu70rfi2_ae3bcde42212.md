---
type: file_edit
title: Patch references/okf-mirror.md to document split-run mirror architecture
description: skill_manage applied 3 patches documenting relocation of OKF bundle builds from mini to pve.local
resource: agentmemory://observation/obs_mu70rfi2_ae3bcde42212
tags: ["file patch", "SMB mount small-file penalty", "split-run architecture", "scoped git add", "BSD mktemp trailing X's", "file_edit"]
timestamp: 2026-09-18T13:53:43.224118+00:00
source: agentmemory
session_id: 20260918_073416_f1006f
importance: 6
confidence: 1
---
# Summary

The skill_manage tool applied three patches to references/okf-mirror.md, documenting a split-run architecture that relocates the 37k-file OKF bundle build from the mini host (SMB-mounted /Volumes/AI) to pve.local due to severe SMB small-file latency. The patches replaced the old single-host submodule table with mini/pve component rows, deprecated the original Step 4 block, and added detailed pitfalls including BSD mktemp template requirements and scoped git commands to avoid parent-repo mode diffs.

## Facts
- 3 patch operations applied successfully to references/okf-mirror.md under skill autonomous-ai-agents/agentmemory-hermes-integration
- Updated mirror component table: replaced submodule/bare-origin rows with mirror script, remote builder (pve), bare origin (historical), and bundle (plain tracked dir)
- Marked pre-2026-09-18 single-host Step 4 block as superseded, preserved as mirror-okf.sh.orig-mini-local.bak
- Added 2026-09-18 split-run section: mini exports via localhost:3111 over SSH gzip stream to pve; pve runs mirror-okf-remote.sh for bridge, scoped git add, commit, push
- Performance: mini SMB mount cost 162-438 ms/file (2.9-4.5 h/run); pve ~0.2 ms/file; full pipeline measured at 22 s wall
- Pitfalls: BSD mktemp requires trailing X's; unscoped git add -A stages parent repo including ~2000 SMB mode-only diffs (100755→100644); use git add -A -- . and git status --porcelain -- .

## Concepts
- file patch
- SMB mount small-file penalty
- split-run architecture
- scoped git add
- BSD mktemp trailing X's

## Files
- `references/okf-mirror.md`

_Importance: 6 · Confidence: 1_
