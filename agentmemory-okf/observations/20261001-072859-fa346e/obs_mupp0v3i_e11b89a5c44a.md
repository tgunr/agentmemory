---
type: CommandRun
title: Git sparse-checkout add src/slic3r-alg in /tmp/PS
description: PrusaSlicer repository partial checkout verification
resource: agentmemory://observation/obs_mupp0v3i_e11b89a5c44a
tags: ["git sparse-checkout", "monorepo partial checkout", "PrusaSlicer", "commandrun"]
timestamp: 2026-10-01T15:32:45.292609+00:00
source: agentmemory
session_id: 20261001_072859_fa346e
importance: 4
confidence: 1
---
# Summary

Verified the sparse-checkout configuration in the PrusaSlicer repo at /tmp/PS, confirmed src/slic3r-alg is already in the sparse-checkout list, explicitly added it, and listed src/ contents to confirm visibility. Exit code 0 indicates the operation succeeded.

## Facts
- Working directory: /tmp/PS (PrusaSlicer git repository)
- git sparse-checkout list shows: resources-src, src/libslic3r, src/slic3r-alg, src/slic3r-biz-parser, src/slic3r-domain, src/slic3r-shared
- Ran git sparse-checkout add src/slic3r-alg to ensure the slic3r-alg directory is included in the sparse checkout
- Subsequent ls src/ output included CMakeLists.txt, PrusaSlicer.cpp, PrusaSlicer.hpp, PrusaSlicer_app_msvc.cpp, libslic3r, slic3r-biz-parser, slic3r-domain, slic3r-shared
- Command exit code: 0, no error

## Concepts
- git sparse-checkout
- monorepo partial checkout
- PrusaSlicer

## Files
- `/tmp/PS`

_Importance: 4 · Confidence: 1_
