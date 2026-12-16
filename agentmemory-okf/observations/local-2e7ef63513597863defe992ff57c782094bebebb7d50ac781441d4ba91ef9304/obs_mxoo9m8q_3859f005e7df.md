---
type: file_edit
title: Update item normalization in actions-popup.js
description: Enhancing dataset scheme support and path handling
resource: agentmemory://observation/obs_mxoo9m8q_3859f005e7df
tags: ["dataset normalization", "CcAdminDesignSelection", "path mapping", "data-cc-item schema", "data-cc-design schema", "file_edit"]
timestamp: 2026-12-15T12:22:54.938054+00:00
source: agentmemory
session_id: local-2e7ef63513597863defe992ff57c782094bebebb7d50ac781441d4ba91ef9304
importance: 6
confidence: 1
---
# Summary

The normalization logic in actions-popup.js was updated to handle two different dataset schemes (generic cc-item and specific cc-design). This ensures better compatibility with CcAdminDesignSelection records and more robust path/relPath reconstruction.

## Facts
- Added support for CcAdminDesignSelection records via data-cc-design-* dataset attributes.
- Included support for extra fields: relPath, ext, thumb, and source.
- Implemented logic to derive estkey from category/subdir/file if missing.
- Improved relPath and path derivation to handle combined directory/file structures.

## Concepts
- dataset normalization
- CcAdminDesignSelection
- path mapping
- data-cc-item schema
- data-cc-design schema

## Files
- `actions-popup.js`

_Importance: 6 · Confidence: 1_
