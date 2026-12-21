---
type: CommandRun
title: agentmemory_observer plugin version drift across Hermes profiles
description: Compared __init__.py copies in top-level and profile plugin dirs via line count and md5
resource: agentmemory://observation/obs_muurss4i_7582cd8cb90e
tags: ["plugin version drift", "profile configuration", "agent memory observer plugin", "md5 checksum comparison", "commandrun"]
timestamp: 2026-10-05T04:49:17.920513+00:00
source: agentmemory
session_id: 20261004_233515_2ac5e9
importance: 5
confidence: 1
---
# Summary

An inspection command compared the agentmemory_observer plugin across Hermes profile directories, revealing version drift: the top-level copy (246 lines) differs from the ai profile copy (259 lines), and both differ from the identical cc/default/ollama/systems copies (270 lines each). designer and worker profiles have no observer plugin installed. This indicates inconsistent plugin deployment across environments.

## Facts
- Top-level plugin at ~/.hermes/plugins/agentmemory_observer/__init__.py: 246 lines, md5 020d9b5bd8ac755cafae832b9d718265, with plugin.yaml present
- Profile copies exist under ai, cc, default, ollama, and systems profiles; designer and worker plugin directories are empty
- Profile ai copy: 259 lines, md5 365c32cbaabef771bfeb3c387e523ee5 (distinct from top-level and other profiles)
- Profiles cc, default, ollama, systems: all 270 lines with identical md5 34aecc03dbb018ce10383352f0d1af2c (distinct from top-level and ai)
- Three distinct versions of the observer plugin exist across the filesystem (top-level, ai, and the cc/default/ollama/systems group)

## Concepts
- plugin version drift
- profile configuration
- agent memory observer plugin
- md5 checksum comparison

## Files
- `~/.hermes/plugins/agentmemory_observer/__init__.py`
- `~/.hermes/plugins/agentmemory_observer/plugin.yaml`
- `~/.hermes/profiles/ai/plugins/agentmemory_observer/__init__.py`
- `~/.hermes/profiles/cc/plugins/agentmemory_observer/__init__.py`
- `~/.hermes/profiles/default/plugins/agentmemory_observer/__init__.py`
- `~/.hermes/profiles/ollama/plugins/agentmemory_observer/__init__.py`
- `~/.hermes/profiles/systems/plugins/agentmemory_observer/__init__.py`

_Importance: 5 · Confidence: 1_
