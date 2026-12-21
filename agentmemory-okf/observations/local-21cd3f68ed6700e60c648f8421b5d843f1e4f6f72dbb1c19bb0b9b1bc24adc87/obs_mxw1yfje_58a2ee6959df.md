---
type: FileRead
title: Tolerant RSS/Atom/RDF feed parser source
description: Python stdlib-only feed detection and parsing module
resource: agentmemory://observation/obs_mxw1yfje_58a2ee6959df
tags: ["RSS parsing", "XML sanitization", "feed detection", "stdlib-only XML parsing", "fileread"]
timestamp: 2026-12-20T16:20:30.890370+00:00
source: agentmemory
session_id: local-21cd3f68ed6700e60c648f8421b5d843f1e4f6f72dbb1c19bb0b9b1bc24adc87
importance: 5
confidence: 1
---
# Summary

A tool returned source code for a lenient feed parsing module that sanitizes near-XML (dropping illegal control chars, fixing bare & and HTML entities) before attempting ElementTree parsing, with content-type or root-element sniffing for feed detection and a FeedParseError fallback path.

## Facts
- Module provides tolerant RSS/Atom/RDF feed detection and parsing using only Python stdlib
- sanitize_xml() strips illegal XML 1.0 characters and fixes bare ampersands/malformed entities before parsing
- looks_like_feed() detects feeds via content type (rss/atom/xml) or by sniffing root element <rss>, <feed>, or <rdf:RDF>
- FeedParseError (ValueError subclass) raised with reason when sanitized document still fails to parse
- FeedDocument and FeedEntry dataclasses define parsed feed structure; FeedEntry.body() returns summary or content
- Imports clean_text, strip_tags, to_epoch from sibling .items module
- Tool output was truncated; full file content not visible

## Concepts
- RSS parsing
- XML sanitization
- feed detection
- stdlib-only XML parsing

## Files
- `feed_parser.py`

_Importance: 5 · Confidence: 1_
