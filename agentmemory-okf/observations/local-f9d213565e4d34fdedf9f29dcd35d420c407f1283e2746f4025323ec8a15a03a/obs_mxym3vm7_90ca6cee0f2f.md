---
type: FileRead
title: Inspect YouTube content skill reference and related paths
description: Terminal command read the skill documentation and checked adjacent script directories
resource: agentmemory://observation/obs_mxym3vm7_90ca6cee0f2f
tags: ["YouTube transcript extraction", "youtube-transcript-api", "uv dependency management", "transcript formatting", "fileread"]
timestamp: 2026-12-22T11:20:09.679274+00:00
source: agentmemory
session_id: local-f9d213565e4d34fdedf9f29dcd35d420c407f1283e2746f4025323ec8a15a03a
importance: 4
confidence: 1
---
# Summary

The tool inspected the YouTube content skill documentation to understand how transcript fetching and formatting are intended to work. It confirmed the helper script location, dependency installation method, supported URL formats, output formats, and validation workflow; the visible output was truncated at 5000 characters.

## Facts
- Command `cat ~/.hermes/skills/media/media-tools/references/youtube-content.md` succeeded and returned the skill reference document.
- The reference documents transcript extraction from YouTube URLs and transformation into chapters, summaries, threads, blog posts, and quotes.
- Setup uses `uv pip install youtube-transcript-api`; helper script is `SKILL_DIR/scripts/fetch_transcript.py`.
- Supported inputs include standard URLs, youtu.be, shorts, embeds, live links, and raw 11-character video IDs.
- Workflow requires fetching with `--text-only --timestamps`, validating output, chunking transcripts over ~50K characters, transforming, and verifying.
- The printed output was capped at 5000 characters, so only the first command's content is visible.

## Concepts
- YouTube transcript extraction
- youtube-transcript-api
- uv dependency management
- transcript formatting

## Files
- `~/.hermes/skills/media/media-tools/references/youtube-content.md`

_Importance: 4 · Confidence: 1_
