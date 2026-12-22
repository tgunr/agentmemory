---
type: CommandRun
title: Found alsoShowCompatible in DPoPcDB6.js search store
description: Searched all .js files in /tmp/atomm for alsoShowCompatible
resource: agentmemory://observation/obs_mxkvov38_0d1b9c2c5c7d
tags: ["JavaScript minified code search", "search store configuration", "alsoShowCompatible", "commandrun"]
timestamp: 2026-12-12T20:39:38.852711+00:00
source: agentmemory
session_id: local-9cc09a3096be232536676a5e452e4acc2a633a36918d6db7c355c829b01657f4
importance: 4
confidence: 1
---
# Summary

A terminal command searched JavaScript files in /tmp/atomm for the string 'alsoShowCompatible' and located one occurrence in DPoPcDB6.js at offset 598850, embedded within a minified search store configuration where it appears as a boolean parameter set to false. This identifies where the compatibility-filter toggle lives in the frontend code.

## Facts
- Command ran: python3 script globbing *.js in /tmp/atomm, printing context around each 'alsoShowCompatible' occurrence
- Single match found in DPoPcDB6.js at byte offset 598850
- Context shows minified searchStore state with params including alsoShowCompatible:!1 (false)
- Command exit code 0, no error, duration 242ms

## Concepts
- JavaScript minified code search
- search store configuration
- alsoShowCompatible

## Files
- `/tmp/atomm/DPoPcDB6.js`

_Importance: 4 · Confidence: 1_
