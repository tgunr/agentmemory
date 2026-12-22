---
type: FileRead
title: Read tests/test_tagger_cache.py
description: post_tool_call hook captured file contents
resource: agentmemory://observation/obs_muwe1txd_fad4787e9675
tags: ["disk cache", "embedding precomputation", "unit test", "mock objects", "pytest tmp_path", "fileread"]
timestamp: 2026-10-06T07:59:57.886471+00:00
source: agentmemory
session_id: 20261006_023315_8272d4
importance: 4
confidence: 1
---
# Summary

Read the test file verifying disk caching for tag embedding precomputation. The test uses mock tokenizer/session objects to confirm embeddings are computed once, persisted to disk, and reused on subsequent calls even when the session would fail, ensuring expensive recomputation is skipped via cache.

## Facts
- File path: tests/test_tagger_cache.py, 52 lines, 1484 bytes
- Defines _DummyTokenizer returning fixed token IDs, _DummyTextSession tracking call count, and _FailingTextSession that raises on run
- test_precompute_tag_embeddings_uses_disk_cache(tmp_path) constructs Tagger via __new__ and manually sets _model_dir, _tokenizer, _txt_session, _text_embeds
- First precompute_tag_embeddings call creates cache file and calls session exactly once
- Second call swaps in _FailingTextSession and clears _text_embeds, yet succeeds by loading cached embeddings, proving cache hit avoids recomputation
- Asserts cache_path.exists(), _txt_session.calls == 1, _text_embeds is not None, and _text_embeds.shape == (2, 3)

## Concepts
- disk cache
- embedding precomputation
- unit test
- mock objects
- pytest tmp_path

## Files
- `tests/test_tagger_cache.py`

_Importance: 4 · Confidence: 1_
