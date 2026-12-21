---
type: file_edit
title: Replace gallery preview dropdown with radio fieldset
description: Patch to gallery.php preview controls for style selection
resource: agentmemory://observation/obs_mx98cg5b_b9810d7f5f3c
tags: ["HTML fieldset and legend", "radio button group", "accessible form controls", "preview mode selector", "gallery UI", "file_edit"]
timestamp: 2026-12-04T17:00:40.511149+00:00
source: agentmemory
session_id: local-ba502811945e5830acf9de24d21c2a936d71c55340063d110d975f988cf095ce
importance: 5
confidence: 1
---
# Summary

The patch changed the gallery preview-style control from a dropdown to a semantic radio group inside a fieldset, improving clarity and accessibility while keeping the original select element hidden. The hidden select retains the same id and options so existing references and JavaScript behavior can still work. This update affects the preview style UI for the whole gallery category.

## Facts
- Patch succeeded on /tmp/hermes-verify-carlton.1vZckvzA/gallery.php
- Replaced the preview style select with a fieldset class mode-picker, legend Choose a preview style (applies to the whole category), and a div class mode-options containing four radio inputs named grid-style with data-preview-mode values original, gold, solid, and random; original is checked
- Retained a hidden select id previewMode with hidden, aria-hidden true, and tabindex -1, containing the same four preview style options for compatibility
- Preserved the color control div id colorControl class color-picker hidden with label for inlayColor and select id inlayColor

## Concepts
- HTML fieldset and legend
- radio button group
- accessible form controls
- preview mode selector
- gallery UI

## Files
- `/tmp/hermes-verify-carlton.1vZckvzA/gallery.php`

_Importance: 5 · Confidence: 1_
