---
type: FileRead
title: Inspected imgtagplus package.json, node_modules, and pytest config
description: Project manifest and test config survey in /Users/davec/Desktop/DXF/imgtagplus-fork
resource: agentmemory://observation/obs_muqiom35_ff28236fdf58
tags: ["npm package manifest", "Tailwind CSS build", "pytest configuration", "ONNX Runtime", "CLIP image tagging", "XMP sidecar files", "fileread"]
timestamp: 2026-10-02T05:23:02.221116+00:00
source: agentmemory
session_id: 20261002_001337_fe479f
importance: 4
confidence: 1
---
# Summary

Surveyed the imgtagplus-fork repository root to understand its build and test setup. The project is a Node/commonjs package with Tailwind-based CSS build tooling and a dependency on a macOS arm64-only Parcel watcher, while Python tests are configured via pytest in pyproject.toml with testpaths "tests" and quiet output. The npm test script is still an unconfigured placeholder, so test execution would need to go through pytest.

## Facts
- package.json: name "imgtagplus", version 1.0.0, main "index.js", license MIT, type "commonjs"
- Description: bulk AI image tagger using CLIP (ViT-B/32) via ONNX Runtime, writing XMP sidecar files compatible with major DAM systems
- Scripts: "build:css" = npx --yes --cache /tmp/npm_cache @tailwindcss/cli -i ./imgtagplus/static/input.css -o ./imgtagplus/static/style.css --minify
- Script "test" is a placeholder: echo "Error: no test specified" && exit 1
- devDependencies: @tailwindcss/cli ^4.2.1, shadcn ^4.1.2, tailwindcss ^4.2.1
- dependencies: @parcel/watcher-darwin-arm64 ^2.5.6, basecoat-css ^0.3.11 (macOS arm64-specific watcher)
- node_modules is present; first entries include @antfu, @babel, @dotenvx
- pyproject.toml line 50 has [tool.pytest.ini_options], line 52 testpaths = ["tests"], line 55 addopts = "-q"
- Command exit code 0; project mixes Node/Tailwind frontend tooling with Python pytest configuration

## Concepts
- npm package manifest
- Tailwind CSS build
- pytest configuration
- ONNX Runtime
- CLIP image tagging
- XMP sidecar files

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/package.json`
- `/Users/davec/Desktop/DXF/imgtagplus-fork/pyproject.toml`

_Importance: 4 · Confidence: 1_
