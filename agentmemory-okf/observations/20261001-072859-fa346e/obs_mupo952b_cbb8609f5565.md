---
type: discovery
title: Search for "Custom" related files in PrusaSlicer repository
description: Analyzing repository structure for custom G-code and parameter handling
resource: agentmemory://observation/obs_mupo952b_cbb8609f5565
tags: ["Custom G-code", "G-code migration", "C++ development", "libslic3r", "discovery"]
timestamp: 2026-10-01T15:11:11.840871+00:00
source: agentmemory
session_id: 20261001_072859_fa346e
importance: 4
confidence: 1
---
# Summary

The user executed a command to map out all files containing "Custom" in their path within the PrusaSlicer repository. This provides a technical roadmap of where custom G-code logic, domain models, and migration tests are located.

## Facts
- Queried GitHub API for the PrusaSlicer master branch tree recursively.
- Identified key files related to CustomGCode, CustomParametersHandling, and CustomGCodeMigration.
- Discovered custom G-code icons in resources/icons/.
- Found unit tests for custom G-code migration and parameter handling.

## Concepts
- Custom G-code
- G-code migration
- C++ development
- libslic3r

## Files
- `src/libslic3r/include/libslic3r/CustomGCode.hpp`
- `src/libslic3r/src/libslic3r/CustomGCode.cpp`
- `src/libslic3r/src/libslic3r/CustomParametersHandling.cpp`
- `src/slic3r-shared/include/Slic3r/App/CustomGCodeMigration.hpp`
- `src/slic3r-shared/test/Slic3r/App/CustomGCodeMigrationTests.cpp`

_Importance: 4 · Confidence: 1_
