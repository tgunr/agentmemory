---
type: FileRead
title: Read learn_prompt.py skill-authoring standards
description: sed -n '1,80p' on the Hermes /learn prompt builder
resource: agentmemory://observation/obs_muweg38r_d13edf99aff3
tags: ["Hermes skill authoring", "/learn prompt", "HARDLINE authoring standards", "skill_manage", "book-to-skill knowledge-base layout", "fileread"]
timestamp: 2026-10-06T08:11:03.143622+00:00
source: agentmemory
session_id: 20261006_025135_6b8442
importance: 6
confidence: 1
---
# Summary

The agent read the first 80 lines of learn_prompt.py, exposing the /learn prompt builder and Hermes' HARDLINE skill-authoring standards. These rules govern frontmatter, body section ordering, and Hermes-tool framing so skills route correctly and remain portable across backends.

## Facts
- File path: /Users/davec/.hermes/hermes-agent/agent/learn_prompt.py
- Defines build_learn_prompt for the /learn command that turns user descriptions into reusable skills via skill_manage
- Hermes HARDLINE frontmatter rules: name lowercase-hyphenated <=64 chars; description ONE sentence <=60 chars ending with period, no marketing words, no skill name repeat; version 0.1.0; author always literal "Hermes"; platforms optional for OS-bound primitives; metadata.hermes.tags Capitalized Relevant Tags
- Body section order: Human Title intro, When to Use, Prerequisites, How to Run, Quick Reference, Procedure, Pitfalls, Verification
- Hermes tools framed in backticks: terminal, read_file, write_file, search_files, patch, web_extract, web_search, vision_analyze, browser_navigate, delegate_task, image_generate, text_to_speech, cronjob, memory, skill_view, execute_code
- No distillation engine or model-tool footprint; works identically on local, Docker, and remote backends
- Knowledge-base layout: lean SKILL.md index + per-chapter references/ (after virgiliojr94/book-to-skill)

## Concepts
- Hermes skill authoring
- /learn prompt
- HARDLINE authoring standards
- skill_manage
- book-to-skill knowledge-base layout

## Files
- `/Users/davec/.hermes/hermes-agent/agent/learn_prompt.py`

_Importance: 6 · Confidence: 1_
