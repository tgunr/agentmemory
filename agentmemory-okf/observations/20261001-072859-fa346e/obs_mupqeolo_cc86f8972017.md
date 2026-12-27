---
type: Search
title: Searched for data_dir references and Directories.cpp
description: Ran grep and find in /tmp/PS/src
resource: agentmemory://observation/obs_mupqeolo_cc86f8972017
tags: ["grep file search", "C++ source code", "Directories.cpp", "search"]
timestamp: 2026-10-01T16:11:29.670670+00:00
source: agentmemory
session_id: 20261001_072859_fa346e
importance: 2
confidence: 1
---
# Summary

A terminal command searched /tmp/PS/src for C++ files containing 'data_dir' and attempted to locate Directories.cpp. The grep returned ten test-related files but no Directories.cpp exists in the tree, suggesting the data_dir references live in test fixtures rather than a central Directories implementation.

## Facts
- 10 C++ files contain 'data_dir', all test files under src/slic3r-shared/test/Slic3r/
- Files found include PresetUpdaterControllerTests.cpp, ExportGcodeTests.cpp, ArrangeInteractorTests.cpp, PresetMetadataLegacyLoaderTests.cpp, ProjectInteractorTests.cpp, PresetUpdaterActionTests.cpp, PresetUpdaterStageTests.cpp, ProjectSettingsInteractorTests.cpp, SceneInteractorTests.cpp, VirtualBedPreviewTests.cpp
- Directories.cpp was not found anywhere under /tmp/PS
- Exit code 0, no errors

## Concepts
- grep file search
- C++ source code
- Directories.cpp

## Files
- `src/slic3r-shared/test/Slic3r/App/PresetUpdater/PresetUpdaterControllerTests.cpp`
- `src/slic3r-shared/test/Slic3r/Biz/ExportGcodeTests.cpp`
- `src/slic3r-shared/test/Slic3r/Biz/ArrangeInteractorTests.cpp`
- `src/slic3r-shared/test/Slic3r/Biz/Preset/IO/PresetMetadataLegacyLoaderTests.cpp`
- `src/slic3r-shared/test/Slic3r/Biz/ProjectInteractorTests.cpp`
- `src/slic3r-shared/test/Slic3r/Biz/PresetUpdater/PresetUpdaterActionTests.cpp`
- `src/slic3r-shared/test/Slic3r/Biz/PresetUpdater/PresetUpdaterStageTests.cpp`
- `src/slic3r-shared/test/Slic3r/Biz/ProjectSettingsInteractorTests.cpp`
- `src/slic3r-shared/test/Slic3r/Biz/Scene/SceneInteractorTests.cpp`
- `src/slic3r-shared/test/Slic3r/Biz/Scene/VirtualBedPreviewTests.cpp`
- `Directories.cpp`

_Importance: 2 · Confidence: 1_
