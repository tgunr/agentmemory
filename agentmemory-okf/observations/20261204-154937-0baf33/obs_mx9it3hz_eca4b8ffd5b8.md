---
type: file_edit
title: Patch gallery lightbox dialog accessibility markup
description: Updated gallery-tagged.php dialog ARIA and added hidden review banner
resource: agentmemory://observation/obs_mx9it3hz_eca4b8ffd5b8
tags: ["HTML dialog accessibility", "aria-describedby", "PHP template edit", "lightbox review banner", "file_edit"]
timestamp: 2026-12-04T21:53:33.431221+00:00
source: agentmemory
session_id: 20261204_154937_0baf33
importance: 2
confidence: 1
---
# Summary

A patch updated the lightbox dialog in gallery-tagged.php to associate the new review banner with the dialog via aria-describedby. The change adds a hidden review-banner element for later review content and was applied successfully.

## Facts
- Patched /private/tmp/hermes-verify-panel-audit/gallery-tagged.php successfully.
- Changed dialog id lb aria-describedby from lbSub to lbSub lbReview.
- Added a hidden review-banner div with id lbReview inside the dialog panel after the image element.
- PHP lint was skipped because no linter is configured for .php files.

## Concepts
- HTML dialog accessibility
- aria-describedby
- PHP template edit
- lightbox review banner

## Files
- `/private/tmp/hermes-verify-panel-audit/gallery-tagged.php`

_Importance: 2 · Confidence: 1_
