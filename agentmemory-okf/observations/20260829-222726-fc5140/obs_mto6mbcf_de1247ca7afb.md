---
type: CommandRun
title: Tested shell argument substitution helper (sub function)
description: Python shlex-based $1/$@ replacement in command templates
resource: agentmemory://observation/obs_mto6mbcf_de1247ca7afb
tags: ["shell quoting", "shlex", "command template substitution", "commandrun"]
timestamp: 2026-09-05T09:30:04.908399+00:00
source: agentmemory
session_id: 20260829_222726_fc5140
importance: 4
confidence: 1
---
# Summary

A Python helper that substitutes shell arguments into command templates using shlex.quote was exercised across normal, unbalanced-quote, and empty inputs. The test reveals two concerns: shlex.quote output is nested inside the template's existing double quotes (producing "'...'" wrapping), and empty arguments leave the $1 placeholder untouched instead of substituting an empty quoted value.

## Facts
- Function sub(cmd, arg) replaces $1 with shlex.quote(arg) and $@ with joined shlex.quote(words)
- Normal input 'fix the login bug in redmine' produces nested quotes: python3 classify.py "'fix the login bug in redmine'"
- Unbalanced quote input 'he said "that was fast' produces python3 classify.py "'he said \"that was fast'"
- Empty arg leaves $1 unsubstituted: python3 classify.py "$1"
- Exit code 0; command required approval due to parser limit/malformed payload

## Concepts
- shell quoting
- shlex
- command template substitution

## Files
- `classify.py`

_Importance: 4 · Confidence: 1_
