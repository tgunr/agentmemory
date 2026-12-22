---
type: file_write
title: HTML article extraction module written
description: Post-tool-call output showing Python source for readability extraction
resource: agentmemory://observation/obs_mxw1zogd_e816406eff3b
tags: ["HTML article extraction", "html.parser", "link scoring", "boilerplate detection", "file_write"]
timestamp: 2026-12-20T16:21:29.101578+00:00
source: agentmemory
session_id: local-21cd3f68ed6700e60c648f8421b5d843f1e4f6f72dbb1c19bb0b9b1bc24adc87
importance: 5
confidence: 1
---
# Summary

A Python module for extracting readable article content from HTML pages was produced. It implements a single-pass HTMLParser that scores links based on structural and textual signals, filters boilerplate, and falls back to full page text when no article link is found. This serves as core content extraction logic for a feed/article processing pipeline.

## Facts
- Status: ok, no error, duration 195ms
- Task ID: 3eee67bf-4fc3-4fe1-ae29-a918ecec4ac1
- Tool call ID: call_b7fbcd3d1e4abcfe6a25acee
- Module uses stdlib html.parser for single-pass document walking
- Exports HtmlLink, HtmlPage, and extract_html
- Links are scored by heading context, main-content ancestry, slug shape, and link text length
- Boilerplate tags (nav, footer, aside, etc.) and "read more"-style text lower scores
- Falls back to page's own readable text when no article-like link survives
- Imports from .items (canonicalize_url, clean_text, collapse_whitespace) and .feeds (sanitize_xml)
- Constants include _MAX_TEXT=20000, _MAX_TITLE=300, _MAX_ANCHOR_TEXT=500

## Concepts
- HTML article extraction
- html.parser
- link scoring
- boilerplate detection

_Importance: 5 · Confidence: 1_
