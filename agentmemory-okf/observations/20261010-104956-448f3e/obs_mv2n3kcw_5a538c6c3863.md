---
type: CommandRun
title: Inspect compression guard logic and commit diff in context_compressor.py
description: Reading agent/context_compressor.py lines 3015-3050 and diff for commit 62fb70d56497
resource: agentmemory://observation/obs_mv2n3kcw_5a538c6c3863
tags: ["context compression", "compression cooldown and structural backoff breaker", "anti-thrash compression guard", "merge conflict resolution", "git diff", "Python", "commandrun"]
timestamp: 2026-10-10T16:59:52.398594+00:00
source: agentmemory
session_id: 20261010_104956_448f3e
importance: 5
confidence: 1
---
# Summary

The agent inspected the compression-guard logic in agent/context_compressor.py and the diff from commit 62fb70d56497 to understand how blocked compression attempts report their cause. The commit adds an `ignore_cooldown` bypass to `_compression_block_reason` so a bypassed cooldown is not reported as the block reason. Notably, the working tree appears to contain unresolved merge conflict markers around that method, which may need resolution before further work.

## Facts
- `should_compress(prompt_tokens)` returns `self.should_compress_info(prompt_tokens)[0]`, a boolean.
- `should_compress_info(prompt_tokens)` returns a `(should_compress, reason)` tuple; reason is None unless compression is blocked, then `"cooldown:<seconds>"` or `"ineffective"`; returns False when tokens fall below `threshold_tokens` or when `_automatic_compression_blocked()` is true.
- Commit 62fb70d56497 is titled "fix(compression): name the guard that blocked an overflow attempt" and modifies `_compression_block_reason` to add keyword-only `ignore_cooldown: bool = False`, computing `cooldown_until = 0.0 if ignore_cooldown else self._summary_failure_cooldown_until`.
- Block reasons loop over "cooldown" and "structural_backoff" labels, returning `f"{label}:{remaining:.0f}"` while remaining time is positive, otherwise returning `"ineffective"` if `_tripped()` is true.
- The working-tree output contains unresolved merge conflict markers (HEAD vs 62fb70d56497) around `_compression_block_reason` in agent/context_compressor.py, indicating the file is in a conflicted state.
- `_tripped()` trips the breaker only on provider-confirmed ineffective compactions; a static fallback still reclaims the window and therefore does not trip it.

## Concepts
- context compression
- compression cooldown and structural backoff breaker
- anti-thrash compression guard
- merge conflict resolution
- git diff
- Python

## Files
- `agent/context_compressor.py`

_Importance: 5 · Confidence: 1_
