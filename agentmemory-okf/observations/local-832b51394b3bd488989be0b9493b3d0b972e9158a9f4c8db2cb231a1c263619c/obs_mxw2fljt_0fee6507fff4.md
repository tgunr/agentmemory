---
type: FileRead
title: Test file for classifier and lead model
description: Python unittest module for opportunity_scanner
resource: agentmemory://observation/obs_mxw2fljt_0fee6507fff4
tags: ["unit testing", "unittest", "stub model client", "test fixtures", "fileread"]
timestamp: 2026-12-20T16:33:51.833410+00:00
source: agentmemory
session_id: local-832b51394b3bd488989be0b9493b3d0b972e9158a9f4c8db2cb231a1c263619c
importance: 5
confidence: 1
---
# Summary

Read a Python test module for the opportunity_scanner project covering classifier and lead model behavior. The file establishes test fixtures, validates Item parsing edge cases, and uses stubbed model clients for deterministic testing.

## Facts
- File contains tests for classifier and lead model, runnable via python3 -m unittest discover -s tests -v
- Imports from opportunity_scanner.classifier, config, model_client, and scoring modules
- Defines helper functions _config(), _item(), _stub(), and _opp() for test fixtures
- ItemTests class validates Item.from_mapping: required url/title/source, body aliases (selftext/body), created_utc parsing, combined text
- Test config includes topics: laser-cutting, cnc, sign-making, cabinetry, automation with associated keywords and skills
- REQUIRED_KEYS set defines opportunity fields: url, title, source, summary, problem, suggested_solution, skills_matched, score, why
- Uses StubModelClient with StubResponse for mocked model responses in tests
- NOW constant set to datetime(2026, 12, 20, 16, 0, tzinfo=timezone.utc)

## Concepts
- unit testing
- unittest
- stub model client
- test fixtures

## Files
- `tests/test_classifier.py`

_Importance: 5 · Confidence: 1_
