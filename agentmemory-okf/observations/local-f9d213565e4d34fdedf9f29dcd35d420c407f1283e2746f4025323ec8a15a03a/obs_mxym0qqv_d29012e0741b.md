---
type: CommandRun
title: Inspect Hermes config skills section and find YouTube-related skills
description: Checked ~/.hermes/config.yaml skills block and searched SKILL.md files for youtube references
resource: agentmemory://observation/obs_mxym0qqv_d29012e0741b
tags: ["Hermes skills configuration", "YouTube content skill", "skill directory layout", "commandrun"]
timestamp: 2026-12-22T11:17:43.399031+00:00
source: agentmemory
session_id: local-f9d213565e4d34fdedf9f29dcd35d420c407f1283e2746f4025323ec8a15a03a
importance: 4
confidence: 1
---
# Summary

Inspected the skills section of ~/.hermes/config.yaml and searched the skills tree for YouTube mentions. The config enables youtube-content as a skill, and three SKILL.md files reference YouTube. Media and social-media skill directories contain media-tools/spotify and social-media subskills respectively.

## Facts
- Config skills list includes youtube-content among enabled skills
- External skill dirs include ~/.hermes/shared-skills
- guard_agent_created: false; inline_shell: false
- YouTube references found in 3 SKILL.md files: media/media-tools, web/browser-authentication, software-development/carltoncrafted-website
- ~/.hermes/skills/media/ contains: media-tools, spotify
- ~/.hermes/skills/social-media/ contains: social-media
- Config also shows slack and streaming settings in the same region

## Concepts
- Hermes skills configuration
- YouTube content skill
- skill directory layout

## Files
- `~/.hermes/config.yaml`
- `~/.hermes/skills/media/media-tools/SKILL.md`
- `~/.hermes/skills/web/browser-authentication/SKILL.md`
- `~/.hermes/skills/software-development/carltoncrafted-website/SKILL.md`

_Importance: 4 · Confidence: 1_
