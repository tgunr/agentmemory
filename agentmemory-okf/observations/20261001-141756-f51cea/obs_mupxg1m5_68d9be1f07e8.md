---
type: CommandRun
title: pytest failure in test_run_no_vector_skips_svg
description: Running tests/test_app_runtime.py with -x stopped on the first failing test
resource: agentmemory://observation/obs_mupxg1m5_68d9be1f07e8
tags: ["pytest", "unittest.mock patch", "MagicMock", "SVG/DXF skipping", "XMP metadata", "tag_image", "commandrun"]
timestamp: 2026-10-01T19:28:30.502954+00:00
source: agentmemory
session_id: 20261001_141756_f51cea
importance: 5
confidence: 1
---
# Summary

The test run stopped at the first failure, which is an AttributeError caused by tagger_cls.return_value being a plain function rather than a mock with assert_not_called, not an assertion about behavior. This suggests the Tagger patch/FakeTagger setup returns a function instead of an object exposing tag_image, so the test needs the mock or fake class structured differently. The exit code 0 from the pipeline is misleading and should be fixed by not piping away pytest's status when validating failures.

## Facts
- Test command: cd /Users/davec/Desktop/DXF/imgtagplus-fork & .venv/bin/python -m pytest -q tests/test_app_runtime.py -x 2>&amp;1 | grep -A 20 "test_run_no_vector_skips_svg"
- Failure: AttributeError: 'function' object has no attribute 'assert_not_called' at tests/test_app_runtime.py:271 in test_run_no_vector_skips_svg
- Failing assertion: tagger_cls.return_value.tag_image.assert_not_called()
- Test intent: --no-vector skips SVG/DXF files entirely (no XMP, no error) and expects run() exit code 0; test used _add_svg(tmp_path / "skipped.svg") and _make_vector_args(tmp_path, no_vector=True)
- Mocks: @patch("imgtagplus.app.Monitor") and @patch("imgtagplus.app.scan"), plus patch("imgtagplus.tagger.Tagger", return_value=FakeTagger()); mock_monitor.stop.return_value is MagicMock(summary=lambda: "test stats")
- Process exit code was 0 despite the test failure because the grep pipeline masked pytest's non-zero status

## Concepts
- pytest
- unittest.mock patch
- MagicMock
- SVG/DXF skipping
- XMP metadata
- tag_image

## Files
- `tests/test_app_runtime.py`

_Importance: 5 · Confidence: 1_
