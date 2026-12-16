---
type: CommandRun
title: Inspect HTML for JS Hooks and Preview Logic
description: Analyzing /tmp/cc-designs-floral.html for preview state management
resource: agentmemory://observation/obs_mxop3zwv_6b8882e65009
tags: ["IntersectionObserver", "JavaScript image manipulation", "DOM state management", "data attributes", "preview mode", "commandrun"]
timestamp: 2026-12-15T12:46:32.335535+00:00
source: agentmemory
session_id: local-80a44513d0079339733563bf12a12be5ee1a4d78c2a530bc505a694485c505d5
importance: 5
confidence: 1
---
# Summary

The user ran a regex-based inspection of a temporary HTML file to map out how the UI handles design previews. This reveals the presence of specific JS hooks like 'previewMode', 'goldImage', and status updates, which are critical for understanding the interaction between the UI and the image rendering logic.

## Facts
- The HTML contains a 'preview-status' element used for displaying preview states (e.g., 'Gold preview', 'Approximate inlay preview').
- 'previewMode' select element controls preview styles: 'original' (Black on white) and 'gold' (Gold on black).
- A 'goldImage' JavaScript function handles artwork transformation logic based on image dimensions.
- IntersectionObserver is used to manage lazy loading/visibility via 'dataset.visible'.
- The system uses 'data-thumb' and 'lbImg' for image management in lightboxes and previews.

## Concepts
- IntersectionObserver
- JavaScript image manipulation
- DOM state management
- data attributes
- preview mode

## Files
- `/tmp/cc-designs-floral.html`

_Importance: 5 · Confidence: 1_
