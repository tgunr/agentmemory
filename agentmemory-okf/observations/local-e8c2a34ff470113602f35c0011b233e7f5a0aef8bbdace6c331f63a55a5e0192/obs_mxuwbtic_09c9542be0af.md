---
type: Search
title: Locate PopClip extensions and inspect PopClip SQLite schema
description: Discovery command listing installed .popclipext bundles and database tables
resource: agentmemory://observation/obs_mxuwbtic_09c9542be0af
tags: ["PopClip extensions", "popclipext", "SQLite schema inspection", "Core Data tables", "macOS Application Support", "search"]
timestamp: 2026-12-19T20:55:11.652087+00:00
source: agentmemory
session_id: local-e8c2a34ff470113602f35c0011b233e7f5a0aef8bbdace6c331f63a55a5e0192
importance: 3
confidence: 1
---
# Summary

Investigated the local PopClip installation to locate extension bundles and inspect the SQLite database schema. This maps where extensions live (and reveals a Downloads copy of the Hermes extension) while showing the DB structure is Core Data-backed with ZPACKAGE/ZPACKAGEFILE/ZOPTIONVALUE tables relevant for extension metadata inspection.

## Facts
- Found installed PopClip extensions under /Users/davec/Library/Application Support/PopClip/Extensions/: plexity-app, ask-hermes (com.hermes), devdocs, notes, rtc, and devonthink3, each prefixed with a short hash directory name in @... format.
- Found an additional extension bundle at /Users/davec/Downloads/Hermes.popclipext.
- PopClip database path: /Users/davec/Library/Application Support/PopClip/Data/PopClip.sqlite.
- The database contains Core Data-style tables including ZPACKAGE, ZPACKAGEFILE, ZLAYOUTITEM, ZOPTIONVALUE, Z_METADATA, Z_MODELCACHE, Z_PRIMARYKEY, plus ZBLOB.
- The database also contains numerous ANSCK* tables (e.g., ANSCKDATABASEMETADATA, ANSCKEVENT, ANSCKHISTORYANALYZERSTATE, ANSCKRECORDMETADATA) and ACHANGE/ATRANSACTION tables, likely inherited from a shared schema or framework.
- Command completed successfully (exit_code 0, duration 62818 ms).

## Concepts
- PopClip extensions
- popclipext
- SQLite schema inspection
- Core Data tables
- macOS Application Support

## Files
- `/Users/davec/Library/Application Support/PopClip/Extensions/@4ctkcx.com.pilotmoon.popclip.extension.perplexity-app.popclipext`
- `/Users/davec/Library/Application Support/PopClip/Extensions/@com.hermes.popclip.extension.ask-hermes.popclipext`
- `/Users/davec/Library/Application Support/PopClip/Extensions/@7a4gkr.com.pilotmoon.popclip.extension.devdocs.popclipext`
- `/Users/davec/Library/Application Support/PopClip/Extensions/@s9zv38.com.pilotmoon.popclip.extension.notes.popclipext`
- `/Users/davec/Library/Application Support/PopClip/Extensions/@8jj623.com.pilotmoon.popclip.extension.rtc.popclipext`
- `/Users/davec/Library/Application Support/PopClip/Extensions/@1w8gze.com.pilotmoon.popclip.extension.devonthink3.popclipext`
- `/Users/davec/Downloads/Hermes.popclipext`
- `/Users/davec/Library/Application Support/PopClip/Data/PopClip.sqlite`

_Importance: 3 · Confidence: 1_
