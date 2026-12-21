---
type: FileRead
title: ImgTagPlus tagging UI design and implementation
description: Read design-session.txt outlining a five-feature tagging interface and implementation notes
resource: agentmemory://observation/obs_muzttwnq_2adb9ef484af
tags: ["ImgTagPlus tagging interface", "taxonomy quick-chips", "keyboard shortcuts", "autocomplete", "batch tagging", "inline tag editor", "JavaScript DOM rendering", "CSS styling", "fileread"]
timestamp: 2026-10-08T17:45:00.559929+00:00
source: agentmemory
session_id: 20261008_123109_5e5bc2
importance: 6
confidence: 1
---
# Summary

The read file captures a design and implementation plan for a faster keyboard-driven tagging interface in ImgTagPlus, with taxonomy quick-chips, rapid key-decision overlays, smart autocomplete, batch apply, and inline editing. The notes describe HTML, JavaScript, and CSS changes and several correctness and rate-limiting fixes. This is useful for continuing the tagging UI work without rereading the full session log.

## Facts
- The file documents designing an innovative, efficient tagging interface for the ImgTagPlus viewer tab; the current main.js and index.html interface uses a lightbox with manual text input for tags.
- Requirements are faster than typing each tag manually, support autocomplete or quick decisions, use taxonomy axes from tags.py and CATEGORY_CONFIG.yaml, support batch or multi-image tagging, and be keyboard-driven for rapid review.
- Taxonomy axes are process, geometry_kind, material_family, machine_context, and output_intent.
- Proposed features are Taxonomy Quick-Chips grouped by axis in the viewer sidebar, Rapid Key-Decision Mode with shortcuts such as P G M opening structured choice overlays, a Smart Autocomplete Bar suggesting taxonomy values plus vocabulary and user tags, Batch Apply for multi-select images, and an Inline Tag Editor outside the lightbox.
- Implementation targets index.html viewer-view UI additions, main.js event handlers and rendering logic, and optional style.css or an inline style block; a new CSS file was created to avoid conflicting with the minified Tailwind bundle.
- Known API surface includes /api/taxonomy, /api/tags/keywords, and a PUT endpoint under /api/tags/user.
- main.js work included extending viewerState, refactoring gallery cards from button elements to divs because buttons cannot contain interactive children, and adding batch selection UI to gallery cards.
- renderLightbox was updated to close autocomplete on navigation and sync chip active states; commitLightboxTags was refactored into reusable commitTagsAtIndex.
- Core feature logic was inserted before the Initialization section, and the lightbox input keydown listener was replaced with autocomplete attachment; batch input autocomplete attachment and dialog wiring were also added.
- Batch selection is cleared on fresh directory load, and a batch toolbar plus Batch Apply dialog HTML were added to index.html; the lightbox sidebar batch hint and Viewer Tips were updated with keyboard shortcuts.
- Correctness fixes included using persisted server tags in applyAxisTagToIndex, fixing card highlight lookup, guarding hotkeys from modifier keys and the batch dialog, pruning dead autocomplete instances, and pacing batch writes to respect the server 60-req per 10s rate limit.
- The observation content is truncated after the hotkey guard work.

## Concepts
- ImgTagPlus tagging interface
- taxonomy quick-chips
- keyboard shortcuts
- autocomplete
- batch tagging
- inline tag editor
- JavaScript DOM rendering
- CSS styling
- rate limiting

## Files
- `/tmp/design-session.txt`
- `/Users/davec/Desktop/DXF/imgtagplus/imgtagplus/static/main.js`
- `/Users/davec/Desktop/DXF/imgtagplus/imgtagplus/static/index.html`
- `/Users/davec/Desktop/DXF/imgtagplus/imgtagplus/tags.py`
- `/Users/davec/Desktop/DXF/imgtagplus/CATEGORY_CONFIG.yaml`

_Importance: 6 · Confidence: 1_
