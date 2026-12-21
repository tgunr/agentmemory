---
type: CommandRun
title: Dedupe and filter chair dataset for recliner candidates
description: Python script over sme_easy_chairs.jsonl in /Users/davec/.hermes/cache/scratch
resource: agentmemory://observation/obs_mupnvkf2_1aa956a63c61
tags: ["product data deduplication", "regex keyword filtering", "recliner chair market research", "price sorting", "data cleaning / noise reduction", "JSONL dataset processing", "commandrun"]
timestamp: 2026-10-01T15:00:38.555139+00:00
source: agentmemory
session_id: 20260929_071815_cfed8c
importance: 4
confidence: 1
---
# Summary

The agent analyzed a scraped chair product dataset (sme_easy_chairs.jsonl), deduplicating 5867 rows to 5413 unique IDs and narrowing to 194 living-room-form recliner candidates via keyword inclusion and exclusion regexes. The printed low-price sample is dominated by cushions, infant/pet items, gaming chairs, and salon chairs, showing the filters are too permissive and need stronger negative keywords and near-duplicate collapsing.

## Facts
- Script run via execute_code in WS = "/Users/davec/.hermes/cache/scratch", reading sme_easy_chairs.jsonl (JSONL of product dicts with keys id, name, brand, price)
- Input rows: 5867 total; 5413 unique after dedupe on p["id"]
- Regex /reclin|push.?back|rocker|wall.?hugg|hi.?leg|high.?leg/ (case-insensitive) on name matched 456 candidates
- Exclusion regex (office|desk|task|patio|lawn|outdoor|zero.?grav|camping|beach|folding|stadium|floor|kids|pet|dog|cover|slipcover|massage|lift) left 194 "living-room form" candidates
- Results sorted ascending by price (null price → 9999) and top 60 printed
- Top results are dominated by noise: ERUULE/Fresh Fab Finds 67x22in & 71x22in chaise lounger cushions ($59.50–$152), Hivvago folding/tanning/pool lounge chairs, 4-in-1 high chairs, baby rockers, gaming chairs, a Roomfitters hydraulic barber chair ($241.19), and camping/recliner sets
- Brands observed: ERUULE, Hivvago, HODETAIL, Fresh Fab Finds, Roomfitters, ARHEDI, WOW PIONEER, Streamdale Furniture
- Price range in visible list: $59.50 to $250.19+; output was truncated
- Duplicate variants of the same cushion product appear repeatedly (e.g., "Fresh Fab Finds 67x22in Chaise Lounger Cushion" at $134 x5), indicating dedupe by id does not collapse near-identical listings

## Concepts
- product data deduplication
- regex keyword filtering
- recliner chair market research
- price sorting
- data cleaning / noise reduction
- JSONL dataset processing

## Files
- `/Users/davec/.hermes/cache/scratch/sme_easy_chairs.jsonl`

_Importance: 4 · Confidence: 1_
