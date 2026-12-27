---
type: CommandRun
title: Explored YouTube references in Hermes agent codebase
description: Searched for YouTube mentions and read youtube-content skill documentation
resource: agentmemory://observation/obs_mxymx7yj_2d508bb64659
tags: ["YouTube transcript extraction", "Hermes agent skill system", "youtube-content skill", "commandrun"]
timestamp: 2026-12-22T11:42:58.699128+00:00
source: agentmemory
session_id: local-f9d213565e4d34fdedf9f29dcd35d420c407f1283e2746f4025323ec8a15a03a
importance: 4
confidence: 1
---
# Summary

The agent executed Python code invoking the terminal tool to search the Hermes agent codebase for YouTube-related references and to read the youtube-content skill documentation. The grep revealed a 'youtube' task registration in onboarding_text.py, and the SKILL.md documented a skill for extracting YouTube transcripts and converting them into summaries, threads, blogs, and chapters. This matters because it establishes the existing YouTube integration pattern and helper script location (scripts/fetch_transcript.py) that future work can build upon.

## Facts
- Tool execute_code ran two terminal commands: grep for YOUTUBE/youtube across hermes_cli, tools, and agent directories; and ls/cat of ~/.hermes/hermes-agent/skills/media/youtube-content/SKILL.md
- Grep found 'youtube' in _PAGE_TASKS tuple at ~/.hermes/hermes-agent/agent/onboarding_text.py line 211
- SKILL.md defines skill name: youtube-content, version 1.0.0, author: Teknium (teknium1), Hermes Agent, license: MIT, platforms: [linux, macos, windows], hermes tags: [YouTube, Video, Transcripts, Media]
- Skill helper script is scripts/fetch_transcript.py, accepts YouTube URLs, youtu.be short links, shorts, embeds, live links, and raw 11-character video IDs
- SKILL supports output formats including chapters (timestamped topic groups) and summary (5-10 sentences)
- Setup requires isolated dev-home package management via pm.sync_venv(['youtube'], explicit=True), not raw pip into Hermes production environment
- Tool call duration: 5845 ms, status: ok, no error

## Concepts
- YouTube transcript extraction
- Hermes agent skill system
- youtube-content skill

## Files
- `~/.hermes/hermes-agent/agent/onboarding_text.py`
- `~/.hermes/hermes-agent/skills/media/youtube-content/SKILL.md`
- `~/.hermes/hermes-agent/skills/media/youtube-content/scripts/fetch_transcript.py`

_Importance: 4 · Confidence: 1_
