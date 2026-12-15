---
type: CommandRun
title: Search for preview and title logic in index.php
description: Remote grep via SSH on alpha site
resource: agentmemory://observation/obs_mx981au0_b7a2edf9ee2b
tags: ["PHP template rendering", "Dynamic image previewing", "Error handling in JS rendering", "CSS variable usage", "commandrun"]
timestamp: 2026-12-04T16:52:00.408472+00:00
source: agentmemory
session_id: 20261204_105144_539964
importance: 4
confidence: 1
---
# Summary

The command executed a remote grep to inspect how previews and titles are handled in the designs index page. This reveals the front-end logic for preview rendering, including error states and CSS styling for the preview controls.

## Facts
- File path: /alpha/sites/cc/designs/index.php
- The file contains PHP logic for displaying design titles using esc(dispName($current['name']))
- CSS classes .preview-controls, .preview-note, and .preview-status are defined
- JavaScript handles dynamic preview rendering with a 'render' function and error handling for non-monochrome designs
- Preview status messages include 'Gold preview', 'Approximate inlay preview', and 'Original shown — preview unavailable'

## Concepts
- PHP template rendering
- Dynamic image previewing
- Error handling in JS rendering
- CSS variable usage

## Files
- `/alpha/sites/cc/designs/index.php`

_Importance: 4 · Confidence: 1_
