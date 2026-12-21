---
type: Search
title: Search finds HERMES_HOME aliases in startup config
description: Searched /Users/davec/.startup for ~/jo|HERMES_HOME
resource: agentmemory://observation/obs_muuvdxi5_a02492d72219
tags: ["shell aliases", "HERMES_HOME environment variable", "zsh dotfiles configuration", "search"]
timestamp: 2026-10-05T06:29:43.514870+00:00
source: agentmemory
session_id: 20261005_010820_5efcee
importance: 3
confidence: 1
---
# Summary

A file search for ~/jo|HERMES_HOME in /Users/davec/.startup found two alias definitions for `jo` in the darwin zsh aliases file. Line 88 appears to have doubled quotes making it likely malformed, while line 90 is a clean definition; both configure HERMES_HOME and run hermes.

## Facts
- Pattern ~/jo|HERMES_HOME matched 2 lines in /Users/davec/.startup/zsh/darwin/aliases.zsh
- Line 88: alias jo=''HERMES_HOME=~/jo hermes'' (extra quotes, potentially malformed)
- Line 90: alias jo='HERMES_HOME=~/jo hermes' (clean single-quoted definition)
- Both aliases set HERMES_HOME to ~/jo and invoke the hermes command

## Concepts
- shell aliases
- HERMES_HOME environment variable
- zsh dotfiles configuration

## Files
- `/Users/davec/.startup/zsh/darwin/aliases.zsh`

_Importance: 3 · Confidence: 1_
