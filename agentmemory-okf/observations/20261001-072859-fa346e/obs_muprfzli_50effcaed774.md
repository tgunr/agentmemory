---
type: CommandRun
title: Search repository for post-processing references
description: git grep and git ls-files in /tmp/PS
resource: agentmemory://observation/obs_muprfzli_50effcaed774
tags: ["post-processing", "GCode", "git grep", "commandrun"]
timestamp: 2026-10-01T16:40:30.195695+00:00
source: agentmemory
session_id: 20261001_072859_fa346e
importance: 3
confidence: 1
---
# Summary

The search located the core GCode post-processing implementation and related configuration files across libslic3r and libpgcode. It is a discovery step only, with no changes made.

## Facts
- Command executed in /tmp/PS with exit code 0.
- git grep -rli 'postprocess' found GCode PostProcessor.cpp/hpp, WipeTower files, MultiMaterialSegmentation.cpp, and CMakeLists.txt among 10 paths.
- git ls-files found PostProcessorConfig.hpp/cpp and PostProcessor.hpp/cpp.
- No repository files were modified.

## Concepts
- post-processing
- GCode
- git grep

## Files
- `src/libslic3r/src/libslic3r/GCode/PostProcessor.cpp`
- `src/libslic3r/src/libslic3r/GCode/PostProcessor.hpp`
- `src/libpgcode/include/Slic3r/Biz/libpgcode/PostProcessorConfig.hpp`
- `src/libpgcode/src/Slic3r/Biz/libpgcode/PostProcessorConfig.cpp`

_Importance: 3 · Confidence: 1_
