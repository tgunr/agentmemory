---
type: CommandRun
title: Inspect dxf-quicklook repository structure and tooling
description: Checked project layout, README, and dxf-colorize availability
resource: agentmemory://observation/obs_mw6ylw4k_3220fab92d08
tags: ["macOS Quick Look", "DXF rendering", "ezdxf", "commandrun"]
timestamp: 2026-11-07T22:12:50.272945+00:00
source: agentmemory
session_id: local-cdff669c98a6dd347b24ef8e668a91db48df28f576fed7c01b816261d0fd6435
importance: 3
confidence: 1
---
# Summary

The repository has two Quick Look implementations, one modern extension and one legacy generator, with corresponding build scripts. The environment also has the Python-based dxf-colorize utility available for DXF rendering support.

## Facts
- dxf-quicklook contains modern/ for macOS 12+ Quick Look preview extensions and src/ for the legacy .qlgenerator implementation.
- modern/ includes Host/main.c, PreviewExtension/PreviewProvider.swift, entitlements, and Info.plist files.
- src/ includes Objective-C preview/thumbnail generators plus render_dxf.py.
- Build scripts are build.sh and modern/build-modern.sh; README excludes build/ and modern/build/ from version control.
- dxf-colorize is installed at /Users/davec/bin/dxf-colorize and begins as a Python 3 script.

## Concepts
- macOS Quick Look
- DXF rendering
- ezdxf

## Files
- `dxf-quicklook/README.md`
- `dxf-quicklook/build.sh`
- `dxf-quicklook/modern/build-modern.sh`
- `dxf-quicklook/src/render_dxf.py`

_Importance: 3 · Confidence: 1_
