---
type: CommandRun
title: Cairo library location check via Homebrew
description: Verified cairo 1.18.4 installed on Apple Silicon Homebrew
resource: agentmemory://observation/obs_mupvbl7g_d3aa8638bcf1
tags: ["cairo graphics library", "Homebrew", "macOS Apple Silicon", "native dependency discovery", "commandrun"]
timestamp: 2026-10-01T18:29:03.385386+00:00
source: agentmemory
session_id: 20261001_124334_7cc652
importance: 3
confidence: 1
---
# Summary

Checked whether the cairo graphics library is available and where it is installed. Confirmed cairo 1.18.4 is installed through Homebrew on an Apple Silicon Mac, with libraries under /opt/homebrew/lib and the Cellar under /opt/homebrew/Cellar/cairo/1.18.4.

## Facts
- Cairo 1.18.4 installed via Homebrew at /opt/homebrew/Cellar/cairo/1.18.4
- Library symlinks present in /opt/homebrew/lib (libcairo.2.dylib, libcairo.dylib, libcairo-gobject, libcairo-script-interpreter)
- brew binary located at /opt/homebrew/bin/brew
- Platform is macOS on Apple Silicon (/opt/homebrew prefix)

## Concepts
- cairo graphics library
- Homebrew
- macOS Apple Silicon
- native dependency discovery

## Files
- `/opt/homebrew/Cellar/cairo/1.18.4/INSTALL_RECEIPT.json`

_Importance: 3 · Confidence: 1_
