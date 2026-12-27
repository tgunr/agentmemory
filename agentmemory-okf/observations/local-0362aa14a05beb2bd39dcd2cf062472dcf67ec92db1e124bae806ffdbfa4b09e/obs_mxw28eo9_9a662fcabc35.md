---
type: file_edit
title: Simplified failing Reddit source demo in reddit_demo.py
description: Patch applied to /tmp/reddit_demo.py via patch tool
resource: agentmemory://observation/obs_mxw28eo9_9a662fcabc35
tags: ["Python source configuration", "Reddit API demo script", "Test script refactoring", "file_edit"]
timestamp: 2026-12-20T16:28:16.329163+00:00
source: agentmemory
session_id: local-0362aa14a05beb2bd39dcd2cf062472dcf67ec92db1e124bae806ffdbfa4b09e
importance: 4
confidence: 1
---
# Summary

A patch simplified /tmp/reddit_demo.py by consolidating the reddit-blocked source configuration to use the url field directly in the initial dict, removing a separate url assignment line, and replacing manual subprocess execution with the run() helper. This streamlines the demo that isolates a failing (403) source from the rest. Lint passed with no errors.

## Facts
- Modified /tmp/reddit_demo.py to set url directly in the reddit-blocked source config instead of using subreddit key plus post-hoc url assignment
- Removed config2["sources"][0]["url"] = ... line and replaced subprocess.run + print calls with run(config_file=WORK / "config2.json")
- Both reddit sources now use url key directly: reddit-blocked points to {base}/r/private/new.json, reddit-lasercutting to {base}/r/lasercutting/new.json
- Patch succeeded, lint status ok, no errors

## Concepts
- Python source configuration
- Reddit API demo script
- Test script refactoring

## Files
- `/tmp/reddit_demo.py`

_Importance: 4 · Confidence: 1_
