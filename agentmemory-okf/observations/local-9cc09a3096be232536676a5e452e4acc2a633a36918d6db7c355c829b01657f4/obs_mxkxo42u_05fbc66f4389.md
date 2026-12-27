---
type: file_edit
title: Added "Also made to order" section to homepage
description: Inserted personalized products grid in index.php collection section
resource: agentmemory://observation/obs_mxkxo42u_05fbc66f4389
tags: ["homepage layout", "custom products section", "personalized made-to-order", "file_edit"]
timestamp: 2026-12-12T21:35:03.078588+00:00
source: agentmemory
session_id: local-9cc09a3096be232536676a5e452e4acc2a633a36918d6db7c355c829b01657f4
importance: 5
confidence: 1
---
# Summary

A new "Also made to order" section was inserted into the homepage collection area, listing six personalized product categories (kitchen/boards, drinkware, pet portraits, gift boxes, ornaments, carved/3D) that link to the contact page for custom quotes. This expands the homepage to showcase custom-made items alongside the main product grid.

## Facts
- Patched /Volumes/alpha/sites/cc/index.php by replacing closing divs before the invitation section
- Inserted a new "more" div with heading "Also made to order" and eyebrow "Personalized, one at a time"
- Added more-grid with six more-item links to /pages/contact.php: Kitchen & boards, Drinkware, Pet portraits & keepsakes, Gift boxes, Ornaments & seasonal, Carved & 3D
- Each item includes a short description and an arrow span
- Added more-note paragraph explaining items start from personal details and inviting quotes
- Patch succeeded with no error

## Concepts
- homepage layout
- custom products section
- personalized made-to-order

## Files
- `/Volumes/alpha/sites/cc/index.php`

_Importance: 5 · Confidence: 1_
