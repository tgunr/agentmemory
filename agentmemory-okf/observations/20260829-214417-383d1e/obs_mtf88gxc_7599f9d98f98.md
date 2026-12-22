---
type: CommandRun
title: Frontmatter parse failed due to missing SKILL.md path
description: Attempted to parse classify skill frontmatter from ~/.hermes but file not found at relative path
resource: agentmemory://observation/obs_mtf88gxc_7599f9d98f98
tags: ["frontmatter parsing", "path resolution", "FileNotFoundError", "skill directory structure", "pathlib", "commandrun"]
timestamp: 2026-08-30T03:05:22.604680+00:00
source: agentmemory
session_id: 20260829_214417_383d1e
importance: 4
confidence: 1
---
# Summary

A terminal command attempted to parse the frontmatter of a classify skill SKILL.md file using _parse_frontmatter from hermes-agent/tools/skills_tool.py, but failed with FileNotFoundError because a relative path was used. The subsequent ls commands to confirm scripts/optimize.py and router.py also yielded no output. The pipeline masked the real failure, so the run must be treated as failed and re-run without piping.

## Facts
- Command ran in ~/.hermes directory with python3
- sys.path inserted with 'hermes-agent' to import tools.skills_tool._parse_frontmatter
- FileNotFoundError: No such file or directory 'hermes-agent/skills/autonomous-ai-agents/classify/SKILL.md'
- Relative path used instead of absolute path caused the failure
- ls of classify/scripts/ and model-selection-routing/scripts/ produced no visible output
- Exit code 0 is misleading because it reflects the last pipeline command, not the python script
- Hint instructs to re-run without pipe to get the real exit code

## Concepts
- frontmatter parsing
- path resolution
- FileNotFoundError
- skill directory structure
- pathlib

## Files
- `~/.hermes/hermes-agent/tools/skills_tool.py`
- `~/.hermes/hermes-agent/skills/autonomous-ai-agents/classify/SKILL.md`

_Importance: 4 · Confidence: 1_
