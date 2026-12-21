---
type: file_edit
title: Seed-based palette offset in gallery-preview, linted and deployed
description: Added source-derived hash seed so region colors vary per image instead of repeating the same palette order
resource: agentmemory://observation/obs_mx97seys_21aab15f196d
tags: ["deterministic color seeding", "palette rotation", "string hash (djb-style *31)", "PHP syntax lint (php -l)", "candidate-then-install deployment", "scp/ssh remote deploy", "file_edit"]
timestamp: 2026-12-04T16:45:05.860737+00:00
source: agentmemory
session_id: 20261204_104002_9430c4
importance: 6
confidence: 1
---
# Summary

To avoid every gallery source rendering regions in identical palette order, a source-string hash seed was computed in-page and folded into the palette index using stride 7. The change was staged through a candidate file on 10.1.2.1, syntax-checked with php -l, then installed to the live site directory with mode 644, so deployment was verified before overwrite.

## Facts
- Edited /Users/davec/.hermes/cache/scratch/gallery-preview/index.php via inline python3 -c patch
- Inserted before the `regions.forEach(function(region,index){` loop: `var seed=0; for(var z=0;z<source.src.length;z++) seed=(seed*31+source.src.charCodeAt(z))>>>0;`
- Replaced `palette[index%palette.length]` with `palette[(index*7+seed)%palette.length]`
- Copied to root@10.1.2.1:/root/gallery-preview-candidate.php via scp
- `php -l` on the candidate reported "No syntax errors detected", exit_code 0
- Installed live with `install -m 644 /root/gallery-preview-candidate.php /alpha/sites/cc/designs/index.php`
- Command flagged for script execution via -c flag but auto-approved under a saved 'always' approval
- Total duration ~1434 ms; timeout 30s

## Concepts
- deterministic color seeding
- palette rotation
- string hash (djb-style *31)
- PHP syntax lint (php -l)
- candidate-then-install deployment
- scp/ssh remote deploy

## Files
- `/Users/davec/.hermes/cache/scratch/gallery-preview/index.php`
- `root@10.1.2.1:/root/gallery-preview-candidate.php`
- `/alpha/sites/cc/designs/index.php`

_Importance: 6 · Confidence: 1_
