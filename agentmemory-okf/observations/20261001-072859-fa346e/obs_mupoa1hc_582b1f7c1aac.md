---
type: FileRead
title: Extract PrusaSlicer Macro Language Documentation
description: Parsing kb.html for macro and expression syntax
resource: agentmemory://observation/obs_mupoa1hc_582b1f7c1aac
tags: ["PrusaSlicer macro language", "G-code macros", "Conditional evaluation", "Ternary operator", "Regular expressions in G-code", "fileread"]
timestamp: 2026-10-01T15:11:53.851793+00:00
source: agentmemory
session_id: 20261001_072859_fa346e
importance: 5
confidence: 1
---
# Summary

The user extracted a segment of the PrusaSlicer knowledge base documentation from a local HTML file. This information outlines the syntax, operators, and limitations of the PrusaSlicer macro language, specifically regarding conditional expressions and vector handling.

## Facts
- PrusaSlicer macro language is incompatible with Slic3r conditional expressions.
- Macros support conditional evaluation, expression evaluation, and legacy placeholder syntax.
- Supported operators include Comparison, Boolean logic (or), Arithmetics, Ternary operator (requires parentheses), and Regular expression matching.
- Strings are identified by double quotes and regular expressions by slashes.
- Multidimensional vectors can only be accessed as simple vector variables resulting in string values (e.g., extruder_variable[1]).

## Concepts
- PrusaSlicer macro language
- G-code macros
- Conditional evaluation
- Ternary operator
- Regular expressions in G-code

## Files
- `/tmp/kb.html`

_Importance: 5 · Confidence: 1_
