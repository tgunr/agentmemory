---
type: Search
title: Search /tmp/atomm JS files for project/template identifiers
description: Grep across all .js files for quoted strings containing "project" or "template"
resource: agentmemory://observation/obs_mxkvkqyj_a965985dfbda
tags: ["grep search", "JS string literal extraction", "project/template naming conventions", "route identifiers", "search"]
timestamp: 2026-12-12T20:36:26.875012+00:00
source: agentmemory
session_id: local-9cc09a3096be232536676a5e452e4acc2a633a36918d6db7c355c829b01657f4
importance: 1
confidence: 1
---
# Summary

A terminal grep was executed over every .js file in /tmp/atomm to find quoted identifiers or route strings containing project or template. The result was only four distinct one-off matches, indicating this naming pattern is scattered rather than centralized in constants, so further targeted inspection may be needed.

## Facts
- Command run: cd /tmp/atomm && grep -ohE '\"[a-z0-9/_-]*(project|template)[a-z0-9/_-]*\"' *.js | sort | uniq -c | sort -rn | head -60
- Only 4 distinct quoted literals matched, each appearing once: \"template-detail-url\", \"show-new-project\", \"my-projects-sub\", and \"/laser-projects\"
- Exit code 0, no error output; grep found no high-frequency repeats (counts were all 1)
- Low match count suggests project/template naming is not concentrated in a small set of quoted constants in the JS files

## Concepts
- grep search
- JS string literal extraction
- project/template naming conventions
- route identifiers

## Files
- `/tmp/atomm`

_Importance: 1 · Confidence: 1_
