---
type: file_write
title: Feed detection and parsing unit tests written
description: Python unittest module for opportunity_scanner.feeds
resource: agentmemory://observation/obs_mxw25ha3_88d5b303a02d
tags: ["unit testing", "RSS parsing", "Atom parsing", "RDF parsing", "feed detection", "XML sanitization", "file_write"]
timestamp: 2026-12-20T16:25:59.739211+00:00
source: agentmemory
session_id: local-21cd3f68ed6700e60c648f8421b5d843f1e4f6f72dbb1c19bb0b9b1bc24adc87
importance: 5
confidence: 1
---
# Summary

A Python unittest file was written to test feed detection, sanitization, and RSS/Atom/RDF parsing in the opportunity_scanner.feeds module. The tests verify content-type-based detection, relative URL resolution, HTML stripping, and date parsing across multiple feed formats.

## Facts
- Tests cover RSS, Atom, and RDF feed parsing via opportunity_scanner.feeds
- Tested functions: looks_like_feed, parse_feed, sanitize_xml, FeedParseError
- DetectionTests validates content-type precedence, content sniffing, HTML rejection, and empty input handling
- RssTests validates kind/title, relative link resolution, HTML stripping in summaries, linkless entries, and ISO date parsing
- AtomTests validates alternate link preference over self links, author extraction, summary content, and published dates
- Fixture files used: rss.xml, atom.xml, page.html loaded from a tests fixtures directory

## Concepts
- unit testing
- RSS parsing
- Atom parsing
- RDF parsing
- feed detection
- XML sanitization

_Importance: 5 · Confidence: 1_
