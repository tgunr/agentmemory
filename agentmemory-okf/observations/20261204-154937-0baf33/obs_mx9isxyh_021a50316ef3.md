---
type: file_edit
title: Add review reason display to gallery design buttons
description: Patched gallery-tagged.php to expose tagged review status and reasons in design buttons
resource: agentmemory://observation/obs_mx9isxyh_021a50316ef3
tags: ["PHP templating", "design grid gallery", "ARIA accessibility", "review tagging", "data attributes", "file_edit"]
timestamp: 2026-12-04T21:53:26.249602+00:00
source: agentmemory
session_id: 20261204_154937_0baf33
importance: 6
confidence: 1
---
# Summary

The patch updates the PHP design gallery template so tagged review designs show their review reason to assistive technology and visually. This supports the panel audit by making cutting-suitability review status clear in the gallery.

## Facts
- Patch to /tmp/hermes-verify-panel-audit/gallery-tagged.php succeeded with status ok and no error.
- The design-grid foreach now sets $isReview when $d['review'] is an array and its tagged value is true.
- It sets $reviewReason to the review reason when present as a non-empty string, otherwise to 'Cutting suitability needs review.'.
- It builds $reviewMessage as 'Review: ' plus the reason only for reviewed designs.
- The design button now includes a data-review attribute with the escaped review message and appends '. ' plus the escaped review message to aria-label when reviewed.
- A conditional review-banner span is added after the meta section, showing 'Review' and the reason for reviewed designs.
- Existing data-name, data-thumb, data-title, data-ext, thumbnail image, name and badge meta, and preview-status span remain in the button.

## Concepts
- PHP templating
- design grid gallery
- ARIA accessibility
- review tagging
- data attributes

## Files
- `/tmp/hermes-verify-panel-audit/gallery-tagged.php`

_Importance: 6 · Confidence: 1_
