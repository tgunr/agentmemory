---
type: file_edit
title: Resolve base href against base URL in HTML extractor
description: Patch in opportunity_scanner/html_extract.py handles the base tag's href with urljoin.
resource: agentmemory://observation/obs_mxw2al0n_bcd623111e8e
tags: ["HTML parsing", "base tag href resolution", "urljoin", "relative URL resolution", "file_edit"]
timestamp: 2026-12-20T16:29:57.863540+00:00
source: agentmemory
session_id: local-21cd3f68ed6700e60c648f8421b5d843f1e4f6f72dbb1c19bb0b9b1bc24adc87
importance: 4
confidence: 1
---
# Summary

The HTML extractor previously stored a base tag href verbatim, which could leave relative URLs unresolved. The edit resolves that href against the extractor's base_url, improving URL handling for parsed documents.

## Facts
- Edited /home/davec/.hermes/kanban/workspaces/t_a432cdc0/opportunity_scanner/html_extract.py in the handle_starttag method around line 130.
- Changed base tag handling from assigning attrs_d["href"] directly to self._base_href to assigning urljoin(self.base_url, attrs_d["href"]).
- The patch reported success and lint status ok with no output.

## Concepts
- HTML parsing
- base tag href resolution
- urljoin
- relative URL resolution

## Files
- `/home/davec/.hermes/kanban/workspaces/t_a432cdc0/opportunity_scanner/html_extract.py`

_Importance: 4 · Confidence: 1_
