---
type: Observation
title: Screen capture of Finder logs directory
description: Computer-use SOM capture at 920x946 in Finder on macOS
resource: agentmemory://observation/obs_mt7k5p85_92c6eccceb86
tags: ["macOS Finder", "computer-use screenshot", "SOM capture mode", "Finder column view", "log file directory", "observation"]
timestamp: 2026-08-24T18:16:59.379306+00:00
source: agentmemory
session_id: 20260824_131405_6c61c0
importance: 2
confidence: 1
---
# Summary

A computer-use screen capture returned a 920x946 SOM screenshot of Finder opened at the logs directory. The capture metadata showed zero interactable elements, while vision analysis described the Finder contents and path. This establishes the current workspace location for subsequent actions.

## Facts
- Capture mode was som, dimensions 920x946, app Finder, with metadata window_title empty and total_elements 0.
- Vision analysis identified the Finder window title as "logs" and a dark-themed Finder interface with sidebar navigation including Recents, Shared, Favorites highlighting user folder davec, and Locations such as Google Drive and Dropbox.
- The browser path was Macintosh HD > Users > davec > .hermes > logs, shown in Column view.
- The .hermes folder included webui, checkpoints, node, and logs; the logs folder contained numerous .log files including errors.log, agent.log, desktop.log, and various bootstrap logs.
- The status bar reported 40 items and 5.99 GB available, and the shareable screenshot was saved to /Users/davec/.hermes/cache/images/computer_use_cabf2599461649caa0b7a0323bee5ea0.png.

## Concepts
- macOS Finder
- computer-use screenshot
- SOM capture mode
- Finder column view
- log file directory

## Files
- `/Users/davec/.hermes/cache/images/computer_use_cabf2599461649caa0b7a0323bee5ea0.png`

_Importance: 2 · Confidence: 1_
