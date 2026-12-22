---
type: file_write
title: Tiny dependency-free HTML tree for order parsers
description: Post-tool-call output showing Python source code for HTML tree utilities
resource: agentmemory://observation/obs_mxuenn3h_933f529b4955
tags: ["HTML tree", "DOM parser", "Python HTMLParser", "order parsers", "file_write"]
timestamp: 2026-12-19T12:40:30.125522+00:00
source: agentmemory
session_id: local-8e515e798b966dfb409efc00c88a1d094f575fbd671a2d00cdc3f55d0d059a1e
importance: 5
confidence: 1
---
# Summary

The tool returned source code for a lightweight, dependency-free HTML tree implementation used by order parsers. It provides a Node class with DOM-like querying (find_all, find, get_text) and tolerant parsing via HTMLParser, explicitly avoiding browser-grade DOM execution and script execution.

## Facts
- Duration: 1761ms, status: ok, no error
- Task ID: bd41b94d-126a-48bc-8d50-666e103cb071
- Implements Node class with __slots__ (tag, attrs, children, parent)
- Uses html.parser.HTMLParser for tolerant HTML tree building
- VOID_ELEMENTS frozenset contains 14 standard HTML void elements
- Supports find_all, find, get_text, iter, ancestors, classes, has_class, has_attr, get
- Depth-first pre-order traversal via iter() method
- Explicitly not browser-grade DOM and never executes anything

## Concepts
- HTML tree
- DOM parser
- Python HTMLParser
- order parsers

_Importance: 5 · Confidence: 1_
