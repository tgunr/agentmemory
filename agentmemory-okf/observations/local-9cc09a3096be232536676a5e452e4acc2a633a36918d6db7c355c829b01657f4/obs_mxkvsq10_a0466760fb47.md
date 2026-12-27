---
type: CommandRun
title: XTool community API search queries with machine filters
description: Ran three curl POST requests against xcs-api.xtool.com/community/v2/web/allpage/search
resource: agentmemory://observation/obs_mxkvsq10_a0466760fb47
tags: ["REST API search", "pagination", "XTool community API", "机型兼容性搜索", "machine compatibility search", "commandrun"]
timestamp: 2026-12-12T20:42:38.916420+00:00
source: agentmemory
session_id: local-9cc09a3096be232536676a5e452e4acc2a633a36918d6db7c355c829b01657f4
importance: 4
confidence: 1
---
# Summary

Three XTool community search API calls were executed to compare results across different machine IDs (ZY015 vs 96) and the alsoShowCompatible flag. Machine 96 returned significantly more results (4307 vs 1742), and toggling alsoShowCompatible had no effect on the returned list for machine 96. The stat section consistently returned all-zero counts with empty requestId.

## Facts
- Endpoint: https://xcs-api.xtool.com/community/v2/web/allpage/search, POST with Content-Type: application/json
- Query 1: machines=[\"ZY015\"] returned pagination total=1742, titles: '[多机型适配] 废土风格 Mad Max | 落日号 Sunset Rover｜飞机残舱改装的六轮越野车', '[多机型适配] Crema Station｜带双隐藏抽屉的复古咖啡机木拼模型桌面收纳摆件'
- Query 2: machines=[96], alsoShowCompatible=true returned pagination total=4307, titles: 'Puzzle pour enfants illustré avec des éléphants et des bulles 16 pieces', 'Puzzle di Natale · 12 tessere'
- Query 3: machines=[96], alsoShowCompatible=false returned identical results to query 2 (total=4307, same titles)
- Command completed successfully: exit_code=0, duration_ms=4006, is_error=false

## Concepts
- REST API search
- pagination
- XTool community API
- 机型兼容性搜索
- machine compatibility search

## Files
- `/tmp/atomm`

_Importance: 4 · Confidence: 1_
