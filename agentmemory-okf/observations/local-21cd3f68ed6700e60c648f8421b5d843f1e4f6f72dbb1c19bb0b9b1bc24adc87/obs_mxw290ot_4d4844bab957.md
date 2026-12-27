---
type: CommandRun
title: HTML readability parser test on page fixture
description: Ran _ReadableParser against tests/fixtures/page.html in kanban workspace
resource: agentmemory://observation/obs_mxw290ot_4d4844bab957
tags: ["HTML readability parser", "opportunity_scanner.html_extract", "test fixture validation", "commandrun"]
timestamp: 2026-12-20T16:28:44.861310+00:00
source: agentmemory
session_id: local-21cd3f68ed6700e60c648f8421b5d843f1e4f6f72dbb1c19bb0b9b1bc24adc87
importance: 3
confidence: 1
---
# Summary

A Python snippet was executed to test the _ReadableParser HTML extraction module against a local test fixture. The parser successfully extracted the page title "Shop Notes | Acme CNC" but found zero links and zero main text elements, indicating the fixture may lack parseable body content or link structures. The command completed successfully with exit code 0.

## Facts
- Working directory: /home/davec/.hermes/kanban/workspaces/t_a432cdc0
- Module: opportunity_scanner.html_extract._ReadableParser
- Input file: tests/fixtures/page.html
- Parser URL: https://shop.example/notes
- Result: title "Shop Notes | Acme CNC", links 0, main text 0
- Exit code 0, duration 352ms, no error

## Concepts
- HTML readability parser
- opportunity_scanner.html_extract
- test fixture validation

## Files
- `tests/fixtures/page.html`
- `opportunity_scanner/html_extract.py`

_Importance: 3 · Confidence: 1_
