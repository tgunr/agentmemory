---
type: FileRead
title: Read court document generator script
description: Inspected /tmp/build_court_document.py lines 200-299 for HTML template and transcript parsing
resource: agentmemory://observation/obs_mu5pgu9k_ebd8e620cf0e
tags: ["court document generation", "HTML/CSS template", "transcript parsing", "imessage-exporter", "attributedBody decoding", "small claims court evidence packet", "fileread"]
timestamp: 2026-09-17T15:49:47.187987+00:00
source: agentmemory
session_id: 20260917_082221_f3ecf0
importance: 3
confidence: 1
---
# Summary

The read exposed the document-generation script's CSS/HTML scaffold and early transcript-parsing logic. This matters because the script is assembling a formatted evidence packet from a macOS Messages export, so its filtering and page-template choices affect the final court filing content.

## Facts
- Read lines 200-299 of /tmp/build_court_document.py; the file has 413 total lines and 17483 bytes, and the read was truncated after line 299.
- The script contains an HTML/CSS template for a court evidence document, including a cover page, table of contents, section headings, and styles for table headers, line numbers, page numbers, narratives, lists, and list items.
- Cover metadata identifies James West as a Montgomery County, Texas landlord-tenant small claims matter; exported September 17, 2026; date range March 14, 2026 to September 16, 2026; 366 total messages.
- Source is the macOS Messages database via imessage-exporter with attributedBody decoding; prepared by Dave [REDACTED]; case is Montgomery County JP Precinct 1 at 300 S. Danville, 936-539-7801.
- Document outline includes I. Relationship Deterioration Narrative, II. Chronological Transcript, III. Evidence Summary by Topic, IV. Financial Summary, and V. Legal Exhibits.
- Parsing logic after the template splits transcript lines, filters metadata, legend, tapback, attachment, local path, and URL lines, and begins formatting messages with line numbers.
- The output indicates a follow-up read with offset=300 is needed to continue past line 299.

## Concepts
- court document generation
- HTML/CSS template
- transcript parsing
- imessage-exporter
- attributedBody decoding
- small claims court evidence packet

## Files
- `/tmp/build_court_document.py`

_Importance: 3 · Confidence: 1_
