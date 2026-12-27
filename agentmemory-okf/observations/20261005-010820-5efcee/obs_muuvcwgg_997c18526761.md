---
type: CommandRun
title: Checked ~/jo and ~/.hermes/hermes-agent repository state
description: Investigated suspected symlink farm and shared repo divergence
resource: agentmemory://observation/obs_muuvcwgg_997c18526761
tags: ["git divergence", "symlink farm", "repository state", "commandrun"]
timestamp: 2026-10-05T06:28:55.501895+00:00
source: agentmemory
session_id: 20261005_010820_5efcee
importance: 4
confidence: 1
---
# Summary

The command found no ~/jo/hermes-agent path or top-level symlinks, so ~/jo does not appear to be a symlink farm. The shared repository is diverged from origin/main, with many commits present on origin/main but not HEAD and a small number of local commits. The remote-tracking metadata stat failed because .git is not a directory.

## Facts
- ~/jo/hermes-agent does not exist
- No top-level symlinks were found under ~/jo
- In ~/.hermes/hermes-agent, HEAD is 15ad5abfd9630a6778b3f2d56ab63dddaccc76df
- origin/main is f5a9361dcc66b0b972fd488b83129561509b3486
- origin/main...HEAD counts are 1719 commits unique to origin/main and 5 commits unique to HEAD
- stat failed because .git is not a directory, so remote-tracking ref mtime could not be read

## Concepts
- git divergence
- symlink farm
- repository state

## Files
- `~/.hermes/hermes-agent`

_Importance: 4 · Confidence: 1_
