---
type: Observation
title: Patch macOS computer-use skill with pixel-driving guidance
description: Skill update for macOS computer-use automation handling custom-drawn Qt UIs and synthetic input failures
resource: agentmemory://observation/obs_mwjjrff9_d24f98886273
tags: ["macOS computer-use automation", "accessibility (AX) elements", "Qt custom-drawn UI", "synthetic input", "vision_analyze", "keyboard shortcuts", "observation"]
timestamp: 2026-11-16T17:38:14.610745+00:00
source: agentmemory
session_id: local-bdeff4a0d071d5405a3452ad4cc18e46de7b4432361b37e2cc7e464d310f0085
importance: 6
confidence: 1
---
# Summary

The macos-computer-use skill was patched with fallback strategies for macOS apps with custom-drawn Qt UIs that expose only window chrome as AX elements. It documents pixel-based driving via capture, vision crop, click, and re-capture verification, keyboard shortcuts, and handling of painted list/tree canvases that swallow synthetic clicks, including asking the user after two drops.

## Facts
- Patched skill "macos-computer-use": apps exposing only window chrome as AX elements (Qt and custom-drawn UIs like PrusaSlicer, many CAD/DAW apps) return menu-bar dumps with nothing clickable inside the window, so element indices are unusable.
- Recommended pixel workflow: capture, vision crop to locate the control, click, then re-capture and read the app's own panel text to confirm (a properties panel whose title or size changes proves the selection landed).
- Synthetic input reports effect: unverifiable, so the re-capture itself is the verification check.
- Keyboard shortcuts are cheaper than hunting icons: press the letter (PrusaSlicer "c" opens the Cut panel) and verify with a capture.
- Painted list/tree canvases swallow clicks: rows inside Qt tree views (object lists, layer lists, file panes) are not AX elements and often not reliably hit by synthetic events; the click returns effect: unverifiable and the follow-up capture reports screen unchanged.
- That is a drop, not a slow UI: do not re-issue the click at nearby coordinates. Instead (a) read list contents from a vision_analyze region crop of the panel to get every row and its badges without indices, (b) confirm what is selected from a different panel that echoes it (properties/info pane title or size readout), (c) after two dropped clicks on the same target, ask the user to click it — one sentence costs less than retries and gives a trustworthy number to read back.

## Concepts
- macOS computer-use automation
- accessibility (AX) elements
- Qt custom-drawn UI
- synthetic input
- vision_analyze
- keyboard shortcuts

_Importance: 6 · Confidence: 1_
