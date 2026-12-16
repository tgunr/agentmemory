---
type: CommandRun
title: Search for design selection API and reveal function
description: Grep investigation of design-selection.js and reveal-in-finder.js
resource: agentmemory://observation/obs_mxoo8cjc_0b729b1d9252
tags: ["Public API", "CustomEvent", "Data Attributes", "Event Subscription", "cc-design-selection-change", "commandrun"]
timestamp: 2026-12-15T12:21:55.704710+00:00
source: agentmemory
session_id: local-2e7ef63513597863defe992ff57c782094bebebb7d50ac781441d4ba91ef9304
importance: 5
confidence: 1
---
# Summary

The user executed grep commands to inspect the implementation details of the design selection API and the reveal functionality. This revealed the public API structure, the event-driven nature of selection changes, and the data attributes used for record identification.

## Facts
- window.CcAdminDesignSelection is the global API for design selection.
- API methods include .getSelected(), .getSelectedIds(), .onChange(fn), and .recordFromElement(el).
- Selection changes trigger a 'cc-design-selection-change' CustomEvent on the window object.
- Elements use data-cc-design-* attributes (id, name, path, rel-path, category, subdir, file, ext, thumb).
- The reveal function uses a fetch call to an endpoint to perform its action.

## Concepts
- Public API
- CustomEvent
- Data Attributes
- Event Subscription
- cc-design-selection-change

## Files
- `/Users/davec/.hermes/kanban/workspaces/t_e30ffb16/work/design-selection.js`
- `/Users/davec/.hermes/kanban/workspaces/t_a8e6443f/reveal-in-finder.js`

_Importance: 5 · Confidence: 1_
