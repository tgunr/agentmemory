---
type: CommandRun
title: Explored Hermes media and YouTube skill references
description: post_tool_call hook output from execute_code terminal exploration
resource: agentmemory://observation/obs_mxym90fh_25b08bf24990
tags: ["Hermes agent skills", "YouTube content processing", "skill references directory", "commandrun"]
timestamp: 2026-12-22T11:24:09.197212+00:00
source: agentmemory
session_id: local-f9d213565e4d34fdedf9f29dcd35d420c407f1283e2746f4025323ec8a15a03a
importance: 4
confidence: 1
---
# Summary

An execute_code tool ran terminal commands to inspect Hermes agent skill definitions and references related to media tools and YouTube content. The media-tools skill explicitly includes YouTube transcript extraction and content conversion capabilities, with a references directory containing output-formats.md. The social-media skill directory was checked but contained no youtube references.

## Facts
- Task ID: local-f9d213565e4d34fdedf9f29dcd35d420c407f1283e2746f4025323ec8a15a03a
- Tool call ID: call_9a04f64559c781502986ad43
- Duration: 6192ms, status ok, no error
- Media-tools SKILL.md lists YouTube content as a section: references/youtube-content.md for extracting transcripts and converting to summaries, threads, blog posts
- YouTube content references directory exists at ~/.hermes/hermes-agent/skills/media/youtube-content/references/ containing output-formats.md
- Social-media SKILL.md grep for 'youtube' returned no matches; directory contains references/ and SKILL.md
- Grep for 'youtube' in hermes_cli/*.py and tools/*.py was truncated in output

## Concepts
- Hermes agent skills
- YouTube content processing
- skill references directory

## Files
- `~/.hermes/skills/media/media-tools/SKILL.md`
- `~/.hermes/skills/social-media/social-media/SKILL.md`
- `~/.hermes/hermes-agent/skills/media/youtube-content/references/output-formats.md`
- `~/.hermes/hermes-agent/hermes_cli/*.py`
- `~/.hermes/hermes-agent/tools/*.py`

_Importance: 4 · Confidence: 1_
