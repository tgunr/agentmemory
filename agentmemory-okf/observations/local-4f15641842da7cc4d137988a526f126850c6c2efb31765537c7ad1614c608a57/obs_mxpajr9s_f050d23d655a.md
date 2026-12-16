---
type: discovery
title: Inspect hours editor form inputs
description: Browser execution to map DOM inputs in profile editing iframe
resource: agentmemory://observation/obs_mxpajr9s_f050d23d655a
tags: ["DOM inspection", "iframe automation", "form element mapping", "discovery"]
timestamp: 2026-12-15T22:46:39.568148+00:00
source: agentmemory
session_id: local-4f15641842da7cc4d137988a526f126850c6c2efb31765537c7ad1614c608a57
importance: 4
confidence: 1
---
# Summary

The agent executed JavaScript within an iframe to scrape all input elements in the hours editor. This was done to identify the exact names, types, and current values of the form controls for automation purposes.

## Facts
- The hours editor is contained within an iframe with 'editprofile' in the source URL.
- Current state: 'Open with no main hours' radio is selected (checked=true).
- Other radio options: 'Open with main hours', 'Temporarily closed', 'Permanently closed'.
- Form contains time range text inputs for all days of the week (Sunday to Saturday).
- Input types identified: text, radio, checkbox.

## Concepts
- DOM inspection
- iframe automation
- form element mapping

## Files
- `/Users/davec/.hermes/cache/browser-use/workspace/local-4f15641842da7cc4d137988a526f126850c6c2efb31765537c7ad1614c608a57`

_Importance: 4 · Confidence: 1_
