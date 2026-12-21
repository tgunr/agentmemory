---
type: CommandRun
title: Map nodes.js line numbers to classes; bug in regex scan
description: Python heredoc introspection of Affinity SDK nodes.js class structure
resource: agentmemory://observation/obs_mujvdm84_b3136a8e73da
tags: ["Affinity SDK nodes.js class hierarchy", "Python regex source introspection", "re.search TypeError on list", "brushFill / fillDescriptor investigation", "RasterNode vs VectorNode fill handling", "commandrun"]
timestamp: 2026-09-27T13:44:00.936691+00:00
source: agentmemory
session_id: 20260927_083354_93e77f
importance: 3
confidence: 1
---
# Summary

The agent ran an ad-hoc Python script to determine which class encloses specific line numbers in nodes.js and to inspect RasterNode/PhysicalNode for brushFill or fill-related members, apparently investigating fill handling for raster vs vector/text nodes. The line-mapping portion succeeded, but the body-inspection portion crashed because the script reused the split list 'src' with re.search instead of the joined source text. A fix requires keeping both the raw string and the split lines (or using '\n'.join(src)) before running the class-body regex.

## Facts
- Ran Python 3.13.2 script in /tmp/affinity-sdk against nodes.js
- Line-to-class mapping: 736 -> Node, 902 -> LogicalNode, 959 -> LogicalNode, 7766 -> TextNode, 8310 -> VectorNode, 2148 -> RasterNode, 2203 -> RasterNodeDefinition
- Second part of the script attempted to check whether RasterNode and PhysicalNode contain 'brushFill' or 'fill'
- Script failed with TypeError: expected string or bytes-like object, got 'list' at re.search
- Cause of failure: src was set to open('nodes.js').read().split('\n'), so regex was applied to a list instead of a joined string
- Reported exit_code 0 despite the Python traceback

## Concepts
- Affinity SDK nodes.js class hierarchy
- Python regex source introspection
- re.search TypeError on list
- brushFill / fillDescriptor investigation
- RasterNode vs VectorNode fill handling

## Files
- `/tmp/affinity-sdk/nodes.js`

_Importance: 3 · Confidence: 1_
