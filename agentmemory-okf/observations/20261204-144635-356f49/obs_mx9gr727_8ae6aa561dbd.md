---
type: CommandRun
title: Verified shapely library dependencies on macOS
description: Terminal command checked GEOS dylibs and linked libraries for shapely C extension
resource: agentmemory://observation/obs_mx9gr727_8ae6aa561dbd
tags: ["shapely GEOS native dependencies", "macOS dynamic library linking", "otool -L", "commandrun"]
timestamp: 2026-12-04T20:56:05.503379+00:00
source: agentmemory
session_id: 20261204_144635_356f49
importance: 4
confidence: 1
---
# Summary

Ran a Python script to inspect the shapely package's native library dependencies on macOS, followed by otool -L on the C extension. Confirmed that libgeos_c and libgeos shared libraries are present in the package's .dylibs directory and that the extension correctly links to them via @loader_path relative path.

## Facts
- Shapely .dylibs directory exists at /opt/homebrew/lib/python3.11/site-packages/shapely/.dylibs
- Found libgeos_c.1.19.2.dylib and libgeos.3.13.1.dylib in .dylibs directory
- Extension /opt/homebrew/lib/python3.11/site-packages/shapely/lib.cpython-311-darwin.so exists
- otool -L shows extension links to @loader_path/.dylibs/libgeos_c.1.19.2.dylib and /usr/lib/libSystem.B.dylib
- Command completed successfully with exit code 0, duration 1923ms
- Task ID: sa-0-ed4c96e9, workdir: /Volumes/www

## Concepts
- shapely GEOS native dependencies
- macOS dynamic library linking
- otool -L

## Files
- `/opt/homebrew/lib/python3.11/site-packages/shapely/.dylibs/libgeos_c.1.19.2.dylib`
- `/opt/homebrew/lib/python3.11/site-packages/shapely/.dylibs/libgeos.3.13.1.dylib`
- `/opt/homebrew/lib/python3.11/site-packages/shapely/lib.cpython-311-darwin.so`

_Importance: 4 · Confidence: 1_
