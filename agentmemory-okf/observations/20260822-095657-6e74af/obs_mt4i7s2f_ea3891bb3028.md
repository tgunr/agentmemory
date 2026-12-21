---
type: FileRead
title: Locate scan_skill_commands in agent/skill_commands.py
description: Read module header and scaffolding markers of Hermes skill slash-command helpers
resource: agentmemory://observation/obs_mt4i7s2f_ea3891bb3028
tags: ["slash command skill invocation", "skill scaffolding markers", "memory provider message extraction", "threading lock around cached registry", "prompt cache stable prefix", "skill name slug sanitization", "fileread"]
timestamp: 2026-08-22T14:59:18.611341+00:00
source: agentmemory
session_id: 20260822_095657_6e74af
importance: 4
confidence: 1
---
# Summary

Read the first 80 lines of agent/skill_commands.py to understand how Hermes scans and publishes skill slash commands across CLI and gateway surfaces, including the locking scheme for the cached command map. It also documents the canonical skill-scaffolding markers and extractor that keep expanded skill bodies out of memory provider storage. The excerpt reveals tight coupling between these markers and both the single-skill and bundle message builders, verified by plugin tests.

## Facts
- scan_skill_commands() defined at agent/skill_commands.py:424, returns Dict[str, Dict[str, Any]]
- Module docstring: shared slash command helpers for skills, used by both CLI (cli.py) and gateway (gateway/run.py) so both surfaces can invoke skills via /skill-name
- Imports: json, logging, os, re, threading, pathlib.Path; hermes_constants.display_hermes_home; agent.prompt_cache_boundary.register_stable_prefix; agent.skill_preprocessing (expand_inline_shell, load_skills_config, substitute_template_vars)
- Module state: _skill_commands dict, _skill_commands_platform, _skill_commands_home, _publish_lock (threading.Lock) guarding the (map, platform-tag, home-tag) triple; scanning stays outside the lock
- Slug sanitizers: _SKILL_INVALID_CHARS = [^a-z0-9-], _SKILL_MULTI_HYPHEN = -{2,}
- Scaffolding markers: _SKILL_INVOCATION_PREFIX = "[IMPORTANT: The user has invoked the ", _SINGLE_SKILL_MARKER = "The full skill content is loaded below.]", _SINGLE_SKILL_INSTRUCTION, _RUNTIME_NOTE = "\n\n[Runtime note:", _BUNDLE_MARKER = " skill bundle,", _BUNDLE_USER_INSTRUCTION = "\nUser instruction: ", _BUNDLE_FIRST_SKILL_BLOCK
- Markers must stay byte-identical to _build_skill_message here and build_bundle_invocation_message in agent/skill_bundles.py; asserted in tests/openviking_plugin/test_openviking.py::test_skill_markers_match_hermes_scaffolding
- extract_user_instruction_from_skill_message recovers only the user's instruction so memory providers (mem0, openviking, hindsight, retaindb, byterover, honcho, supermemory) don't store raw skill bodies
- _SKILL_NAME_RE extracts skill name from first quoted span after the invocation prefix; SKILL_SCAFFOLD_SQL_LIKE = _SKILL_INVOCATION_PREFIX + "%" for SQL LIKE listing queries; SKILL_EXCERPT_JOINT = "\x1e" marks head/tail join in preview queries

## Concepts
- slash command skill invocation
- skill scaffolding markers
- memory provider message extraction
- threading lock around cached registry
- prompt cache stable prefix
- skill name slug sanitization

## Files
- `agent/skill_commands.py`
- `agent/skill_bundles.py`
- `agent/skill_preprocessing.py`
- `agent/prompt_cache_boundary.py`
- `hermes_constants.py`
- `cli.py`
- `gateway/run.py`
- `tests/openviking_plugin/test_openviking.py`

_Importance: 4 · Confidence: 1_
