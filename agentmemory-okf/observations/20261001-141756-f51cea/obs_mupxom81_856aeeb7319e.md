---
type: CommandRun
title: CLI patch reveals --no-vector and --vector-px arguments
description: Viewing lines 190-208 of /tmp/cli-full.patch in imgtagplus-fork
resource: agentmemory://observation/obs_mupxom81_856aeeb7319e
tags: ["argparse CLI arguments", "SVG/DXF vector rasterization", "commandrun"]
timestamp: 2026-10-01T19:35:10.462488+00:00
source: agentmemory
session_id: 20261001_141756_f51cea
importance: 5
confidence: 1
---
# Summary

A terminal command displayed lines 190-208 of a patch file, revealing two new CLI flags being added to an argparse parser in the imgtagplus-fork project. The --no-vector flag skips SVG/DXF vector drawing rasterization, while --vector-px controls output resolution for SVG/DXF conversion with a 1024px default.

## Facts
- Patch file /tmp/cli-full.patch adds two arguments to build_parser() argparse setup
- --no-vector (store_true, default=False): Skip SVG/DXF vector drawings instead of rasterizing and tagging them
- --vector-px (type=int, default=1024): Longest raster side in px when converting SVG/DXF drawings
- Arguments inserted immediately before the Logging section in the parser
- Command ran in working directory /Users/davec/Desktop/DXF/imgtagplus-fork
- Patch diff context: @@ -387,6 +313,18 @@ def build_parser() -> argparse.ArgumentParser

## Concepts
- argparse CLI arguments
- SVG/DXF vector rasterization

## Files
- `/tmp/cli-full.patch`

_Importance: 5 · Confidence: 1_
