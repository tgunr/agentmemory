---
type: FileRead
title: Read lightbox tag autocomplete and taxonomy quick-chips
description: Partial read of static/index.html lines 617-676 in imgtagplus
resource: agentmemory://observation/obs_muztj26s_b93533234c8b
tags: ["DXF image tagging", "HTML frontend", "lightbox tag autocomplete", "taxonomy quick-chips", "keyboard shortcuts", "DOM element IDs", "Tailwind CSS classes", "fileread"]
timestamp: 2026-10-08T17:36:34.513114+00:00
source: agentmemory
session_id: 20261008_123109_5e5bc2
importance: 2
confidence: 1
---
# Summary

The read exposed frontend DOM for lightbox tag entry and taxonomy quick-chips in imgtagplus. It matters because these IDs and shortcuts likely drive JavaScript behavior for tag addition, autocomplete filtering, and taxonomy overlay opening.

## Facts
- Read /Users/davec/Desktop/DXF/imgtagplus/imgtagplus/static/index.html with offset 617 and limit 60.
- The markup contains a Smart Autocomplete Bar for adding tags in a lightbox, with input id lightbox-new-tag-input, maxlength 64, autocomplete off, and placeholder indicating search across taxonomy, vocabulary, and user tags.
- An autocomplete dropdown id lightbox-autocomplete-dropdown is hidden by default, absolutely positioned below the input, and contains a items container id lightbox-autocomplete-items.
- An Add Tag button id lightbox-add-tag-btn has class btn-outline text-xs, and the UI says Enter can also add the tag.
- A Taxonomy Quick-Chips section id taxonomy-quick-chips advertises keyboard shortcuts P, G, M, C, and O to open overlays.
- Visible taxonomy axis groups include Process under key P, Geometry Kind under key G, and Material under key M, with chip containers taxonomy-chips-process and taxonomy-chips-geometry; the returned content was truncated before remaining axes.

## Concepts
- DXF image tagging
- HTML frontend
- lightbox tag autocomplete
- taxonomy quick-chips
- keyboard shortcuts
- DOM element IDs
- Tailwind CSS classes

## Files
- `/Users/davec/Desktop/DXF/imgtagplus/imgtagplus/static/index.html`

_Importance: 2 · Confidence: 1_
