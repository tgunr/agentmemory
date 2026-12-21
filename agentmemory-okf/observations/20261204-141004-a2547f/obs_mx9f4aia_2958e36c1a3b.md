---
type: CommandRun
title: Environment probe: node present, no chromium/google-chrome
description: Checked template file and available browser binaries from /Volumes/www
resource: agentmemory://observation/obs_mx9f4aia_2958e36c1a3b
tags: ["environment probe", "headless browser availability", "chromium detection", "Node.js toolchain", "PATH resolution", "commandrun"]
timestamp: 2026-12-04T20:10:17.266724+00:00
source: agentmemory
session_id: 20261204_141004_a2547f
importance: 4
confidence: 1
---
# Summary

A terminal probe confirmed the design template at /Volumes/alpha/sites/cc/designs/index.php is present and Node.js is available via ~/.hermes/node/bin/node, but neither chromium nor google-chrome exists on PATH. This means any headless-browser/rendering step will fail unless an alternative browser binary or install path (e.g. Playwright's bundled Chromium or a macOS /Applications/Google Chrome.app path) is used. The non-zero exit was caused solely by the missing browser checks, not by a failed template lookup.

## Facts
- Working directory resolved to /Volumes/www
- Template file exists at /Volumes/alpha/sites/cc/designs/index.php ("template available")
- node is installed at /Users/davec/.hermes/node/bin/node
- command -v chromium returned nothing (not installed/not on PATH)
- command -v google-chrome returned nothing (not installed/not on PATH)
- Overall exit code 1 due to the failed binary lookups; duration 124ms, task_id sa-1-65c67677

## Concepts
- environment probe
- headless browser availability
- chromium detection
- Node.js toolchain
- PATH resolution

## Files
- `/Volumes/alpha/sites/cc/designs/index.php`

_Importance: 4 · Confidence: 1_
