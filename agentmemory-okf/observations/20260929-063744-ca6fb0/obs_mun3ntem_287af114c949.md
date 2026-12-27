---
type: CommandRun
title: dxf-colorize syntax check and CLI mode inspection
description: Verified Python syntax and reviewed argparse help for /Users/davec/usr/bin/dxf-colorize
resource: agentmemory://observation/obs_mun3ntem_287af114c949
tags: ["argparse mode validation", "dxf-colorize CLI", "viridis colormap", "ramp spatial gradient", "commandrun"]
timestamp: 2026-09-29T19:59:12.283707+00:00
source: agentmemory
session_id: 20260929_063744_ca6fb0
importance: 5
confidence: 1
---
# Summary

Ran py_compile on dxf-colorize and grepped its --help output. The script compiles cleanly and its argparse definition exposes color modes including viridis, ramp, solid, outline, unique, palette, size, and random. The legacy "gradient" mode is no longer accepted; ramp replaces it with configurable hex gradient stops and rate. This confirms the current CLI contract for colorization behavior.

## Facts
- python3 -m py_compile passed: "syntax OK"
- Supported modes: unique, palette, size, viridis, ramp, random, solid, outline
- viridis mode: classic viridis colormap by x+y position
- ramp mode: spatial gradient, configured with --ramp-colors and --ramp-rate
- solid mode: single --color fill, no PNG/PDF print produced
- Old mode "gradient" is rejected by argparse; usage lists only the new mode set
- --color-names [palette|all] prints built-in color names and exits

## Concepts
- argparse mode validation
- dxf-colorize CLI
- viridis colormap
- ramp spatial gradient

## Files
- `/Users/davec/usr/bin/dxf-colorize`

_Importance: 5 · Confidence: 1_
