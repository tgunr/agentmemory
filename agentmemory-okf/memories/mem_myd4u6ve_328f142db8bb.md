---
type: Fact
title: Website Collection in Markdown — Abacus ChatLLM session, 2025-12-24
source: abac
description: Website Collection in Markdown — Abacus ChatLLM session, 2025-12-24
source: abacus | session: abacus:1c19b7cb3 | date: 2025-12-24 | messages: 16
deployment: ChatLLM Deployment (8c5cbe314) | abacus_pro
resource: agentmemory://memory/mem_myd4u6ve_328f142db8bb
tags: ["abacus", "conversation", "chatllm", "abacus-session:1c19b7cb3", "abacus-deployment:8c5cbe314", "abacus-project:chatllm-teams"]
timestamp: 2027-01-01T15:13:12.640Z
source: agentmemory
strength: 7
---
# Content

Website Collection in Markdown — Abacus ChatLLM session, 2025-12-24
source: abacus | session: abacus:1c19b7cb3 | date: 2025-12-24 | messages: 16
deployment: ChatLLM Deployment (8c5cbe314) | abacus_project: chatllm-teams | type: CHATLLM
models: RouteLLM, OPENAI_GPT5_1_THINKING, OPENAI_GPT5_1, OPENAI_GPT5_2, CLAUDE_V4_5_SONNET
raw: ~/data/abacus-export/raw/1c19b7cb3.json | transcript: /home/davec/data/abacus-export/normalized/markdown/1c19b7cb3.md
record-sha256: ddfa8b7f 9ae8b03f fc6575aa e2282f5e 9b39bb9d 7134e49d 3a60fb60 aaafd159 | content-sha256: bf2487c8 0842504b 402d8bc9 eec594c0 13e94eee 19ed06e3 926fd74c dc382045
USER [2025-12-24 16:02:33]: Look at the web page and gather up all the websitrs and organize into a nice markdown reference. https://www.youtube.com/watch?v=chTP5yDJETU&list=WL

ASSISTANT [2025-12-24 16:03:37]: I’m not able to see the actual page contents (description, links, etc.) for that specific YouTube URL through the tools I have, so I **can’t reliably extract “all the websites” directly from that video page**.

I can still help in two ways—pick whichever you prefer:

---

### Option 1 – You get *exactly* what’s on that page

1. On the YouTube page, copy:
   - The video description, and/or  
   - Any list of links/websites shown there (you can just paste the whole thing).
2. Paste that text here.
3. I’ll:
   - Detect all URLs
   - Normalize them (remove tracking params, duplicates)
   - Group them into a **clean Markdown reference**, e.g.:

   ```markdown
   ## 3D Model Repositories

   - [Printables](https://www.printables.com) – Short description...
   - [Thingiverse](https://www.thingiverse.com) – Short description...

   ## Commercial / Premium Model Sites

   - [Cults3D](https://cults3d.com) – Short description...
   ```

This way the list is guaranteed to match what’s actually on that video page.

---

### Option 2 – Curated Markdown reference of major 3D-printing websites (not tied to that video)

If you’re okay with a **general “best 3D printing sites” cheat sheet** (instead of exactly what’s in that video), I can put together a Markdown reference like:

```markdown
## Free & Community 3D Model Repositories

- [Printables](https://www.printables.com) – Strong focus on functional prints and contests.
- [Thingiverse](https://www.thingiverse.com) – One of the oldest, huge legacy library.
- [MakerWorld](https://makerworld.com) – Bambu Lab’s ecosystem with tuned profiles.

## Mixed Free / Paid Model Marketplaces

- [Cults3D](https://cults3d.com) – Lots of paid high-quality designs and some free.
- [MyMiniFactory](https://www.myminifactory.com) – Big on minis, tabletop, creators.
- [CGTrader](https://www.cgtrader.com) – General 3D assets, many printable.

## Specialty / Niche Sites

- [3DLabPrint](https://3dlabprint.com) – High-quality printable RC airplanes.
- [Printables-based Collections] – (e.g., specific designers or tags, if you tell me your interests)
```

If you want this, tell me:
- Just “general 3D printing stuff”, **or**
- Your focus (e.g. “tabletop minis”, “RC planes”, “practical prints”, “props & cosplay”).

---

Reply with either:

- “I’ll paste the description/links” → then paste it, and I’ll turn it into a polished markdown reference, or  
- “Give me the generic curated reference for X type of models” → and I’ll generate that.

USER [2025-12-24 16:03:45]: Npot the video the sites listed into the MORE section

ASSISTANT [2025-12-24 16:03:52]: I don’t have a way to directly read the “More” section of that specific YouTube page through the tools I’m given, so I can’t safely scrape those links myself.

If you want **exactly** the sites from that section, the most reliable workflow is:

1. On the YouTube page:
   - Click **“More”** under the description.
   - Select and copy **everything** in the description (don’t worry about the formatting).
2. Paste that text here (just raw text is fine).

I’ll then:

1. **Extract all URLs** (including ones like `printables.com`, `cults3d.com` even if they’re missing `https://`).
2. **Normalize / dedupe** them.
3. **Organize them into a clean Markdown reference**, grouped by type. For example:

```markdown
### 3D Model Repositories

- [Printables](https://www.printables.com) – Community-driven repository for free 3D models.
- [Thingiverse](https://www.thingiverse.com) – Large legacy library of printable designs.
- [MakerWorld](https://makerworld.com) – Bambu Lab’s model sharing and profiles platform.

### Paid / Premium Models

- [MyMiniFactory](https://www.myminifactory.com) – Curated models, lots of minis and characters.
- [Cults3D](https://cults3d.com) – Mixed free/paid models, many high-detail designs.

### Niche / Specialty

- [3DLabPrint](https://3dlabprint.com) – RC airplanes optimized for 3D printing.
- [KIRI Engine](https://www.kiriengine.app) – 3D scanning and photogrammetry software.
```

Just paste the text from the “More” section and I’ll handle the rest.

USER [2025-12-24 16:04:42]: Here are the links, organize them into a table: ✅ APPS LINKS ✅
►3DCollection: https://play.google.com/store/apps/de...
►3DGO: https://play.google.com/store/apps/de...
►3DROP: https://play.google.com/store/apps/de...
►Thangs: https://play.google.com/store/apps/de...
►Thinger (Android/iOS): https://play.google.com/store/apps/de...

✅ WEB DATABASE LINKS! ✅
3D Warehouse | https://3dwarehouse.sketchup.com
3D Kitbash | https://3dkitbash.com
3DExport | https://3dexport.com
3Dfindit | https://www.3dfindit.com
3DGeeks | https://www.3dgeeks.app
3DOrchard | https://3dorchard.com
3DSky | https://3dsky.org
AfricanFossils.org | https://africanfossils.org
Alter Ego Armory | https://www.etsy.com/shop/AlterEgoArmory
Ameede | https://www.ameede.com
Blendswap | https://www.blendswap.com
CGTrader | https://www.cgtrader.com
Creality Cloud | https://www.crealitycloud.com
Cults3D | https://www.cults3d.com
Do3D | https://www.do3d.com
Embodi3D | https://www.embodi3d.com
Evermotion | https://www.evermotion.org
Fab365 | https://fab365.net
FatDragonGames FDGFiles | https://www.fatdragongames.com/fdgfiles
FlatPyramid | https://www.flatpyramid.com
Free3D | https://free3d.com
GrabCAD | https://grabcad.com
Hero's Hoard | https://www.heroshoard.com
Hive3D / Cubee Hive | https://hive3d.io
Hum3D | https://hum3d.com
Instructables | https://www.instructables.com
MakerOnline: https://makeronline.com/en/
MakerWorld | https://makerworld.com
MyMiniFactory | https://www.myminifactory.com
NASA 3D Models | https://nasa3d.arc.nasa.gov/models
NIH 3D Print Exchange | https://3dprint.nih.gov
Nikko Industries | https://nikkoindustries.com
Patreon.com | https://www.patreon.com
Pinshape | https://pinshape.com
Printables | https://www.printables.com
Redpah | https://redpah.com
Sketchfab | https://sketchfab.com
Smithsonian 3D | https://3d.si.edu
STLFinder | https://www.stlfinder.com
STLFlix | https://www.stlflix.com
SuperHive | https://www.superhive.com
Thangs | https://www.thangs.com
Thingiverse | https://www.thingiverse.com
Threeding | https://www.threeding.com
Toymakr3D | https://www.toymakr3d.com
TraceParts | https://www.traceparts.com
TurboSquid | https://www.turbosquid.com
Yeggi | https://www.yeggi.com
YouMagine | https://www.youmagine.com

❤️ Website: http://www.my3dprintlab.net ❤️

ASSISTANT [2025-12-24 16:05:09]: Here’s a clean Markdown table with all the links you provided, grouped by type.

### App Links

| Name              | Platform      | Link |
|-------------------|---------------|------|
| 3DCollection      | Android       | https://play.google.com/store/apps/de... |
| 3DGO              | Android       | https://play.google.com/store/apps/de... |
| 3DROP             | Android       | https://play.google.com/store/apps/de... |
| Thangs (App)      | Android       | https://play.google.com/store/apps/de... |
| Thinger           | Android / iOS | https://play.google.com/store/apps/de... |

### Web Database & Site Links

| Name                          | Notes (from name/context only)      | URL |
|-------------------------------|-------------------------------------|-----|
| 3D Warehouse                  | SketchUp model library              | https://3dwarehouse.sketchup.com |
| 3D Kitbash                    | 3D models / kits                    | https://3dkitbash.com |
| 3DExport                      | 3D model marketplace                | https://3dexport.com |
| 3Dfindit                      | 3D/engineering search               | https://www.3dfindit.com |
| 3DGeeks                       | 3D model app/site                   | https://www.3dgeeks.app |
| 3DOrchard                     | Online 3D models                    | https://3dorchard.com |
| 3DSky                         | 3D assets                           | https://3dsky.org |
| AfricanFossils.org            | Fossil 3D models                    | https://africanfossils.org |
| Alter Ego Armory              | Props/armory (Etsy shop)            | https://www.etsy.com/shop/AlterEgoArmory |
| Ameede                        | 3D models                           | https://www.ameede.com |
| Blendswap                     | Blender asset sharing               | https://www.blendswap.com |
| CGTrader                      | 3D marketplace                      | https://www.cgtrader.com |
| Creality Cloud                | Creality model/cloud platform       | https://www.crealitycloud.com |
| Cults3D                       | 3D model marketplace                | https://www.cults3d.com |
| Do3D                          | Props & cosplay models              | https://www.do3d.com |
| Embodi3D                      | Medical 3D models                   | https://www.em

… [13813 chars omitted — full transcript in /home/davec/data/abacus-export/normalized/markdown/1c19b7cb3.md] …

e-importing (some apps filter by extension even if the contents are the same):

- `devonagent_search_set.opml`
- `devonagent_search_set.html`

### I can generate the correct import file—but I need one detail
In DevonAgent, when you click Import, what file extensions does the file picker allow? (Or what does the error message say?)

Reply with either:
- A screenshot of the import dialog, **or**
- The list of allowed extensions (e.g. “OPML, HTML, …”).

Once you tell me that, I’ll output the list in the exact format (OPML or bookmark HTML) that DevonAgent will recognize.

USER [2026-01-13 16:25:20]: looks like it knows opml

ASSISTANT [2026-01-13 16:26:17]: [attachments: 3d_printing_search_set.opml]

Perfect! I've created **`3d_printing_search_set.opml`** for you.

### What's inside
- All 50+ websites organized into **3 categories**:
  - **3D Printing Mobile Apps** (the 5 Android/iOS apps)
  - **3D Model Repositories & Marketplaces** (the main list)
  - **Creator Websites** (My 3D Print Lab)

- Each site is a proper OPML `<outline>` entry with `text` (name) and `url` attributes.

### To import into DevonAgent
1. **Download** the file from the UI above ☝️
2. Open **DevonAgent**
3. Go to **File → Import** (or open your Search Set manager)
4. Select **`3d_printing_search_set.opml`**
5. DevonAgent should recognize it and import all sites with their folder structure intact

The sites will appear organized by category, making it easy to search across all 3D printing resources at once!
