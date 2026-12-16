---
type: file_write
title: Write integration tests for CcAdminDesignSelection and CcRevealInFinder
description: Adding sibling component tests to validate design selection and file reveal logic
resource: agentmemory://observation/obs_mxooakxa_8210e643e58d
tags: ["integration testing", "CustomEvent", "DOM data attributes", "component integration", "CcAdminDesignSelection", "CcRevealInFinder", "file_write"]
timestamp: 2026-12-15T12:23:39.886281+00:00
source: agentmemory
session_id: local-2e7ef63513597863defe992ff57c782094bebebb7d50ac781441d4ba91ef9304
importance: 5
confidence: 1
---
# Summary

The user is writing integration tests to ensure that the design selection component and the 'Reveal in Finder' component work together correctly. The tests cover successful file reveals, error message displays, event-driven UI updates, and data attribute parsing for DOM elements.

## Facts
- Tests verify that CcRevealInFinder preserves full record metadata (id, relPath, path, source, category) when status is 'ok'.
- Tests verify error handling when CcRevealInFinder returns a non-ok status (e.g., 'missing').
- Tests validate that the 'cc-design-selection-change' CustomEvent correctly drives the UI popup.
- Tests include a DOM fallback check using data-cc-design-* attributes on checkboxes.

## Concepts
- integration testing
- CustomEvent
- DOM data attributes
- component integration
- CcAdminDesignSelection
- CcRevealInFinder

## Files
- `path/to/test/file (implied from context)`

_Importance: 5 · Confidence: 1_
