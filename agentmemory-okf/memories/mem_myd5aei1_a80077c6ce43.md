---
type: Fact
title: EufyMaker Ink Modes — Abacus ChatLLM session, 2026-03-26
source: abacus | sessio
description: EufyMaker Ink Modes — Abacus ChatLLM session, 2026-03-26
source: abacus | session: abacus:33b4f1ed5 | date: 2026-03-26 | messages: 6
deployment: ChatLLM Deployment (8c5cbe314) | abacus_project: chatll
resource: agentmemory://memory/mem_myd5aei1_a80077c6ce43
tags: ["abacus", "conversation", "chatllm", "abacus-session:33b4f1ed5", "abacus-deployment:8c5cbe314", "abacus-project:chatllm-teams"]
timestamp: 2027-01-01T15:25:48.943Z
source: agentmemory
strength: 7
---
# Content

EufyMaker Ink Modes — Abacus ChatLLM session, 2026-03-26
source: abacus | session: abacus:33b4f1ed5 | date: 2026-03-26 | messages: 6
deployment: ChatLLM Deployment (8c5cbe314) | abacus_project: chatllm-teams | type: CHATLLM
models: RouteLLM, GEMINI_3_FLASH
raw: ~/data/abacus-export/raw/33b4f1ed5.json | transcript: /home/davec/data/abacus-export/normalized/markdown/33b4f1ed5.md
record-sha256: 863b6753 aafc9e91 1077110d 09348f0e 79d964de 91048599 2f66540c 905c5364 | content-sha256: 9cac2c56 6548d593 acc17c9c 0d296b53 1cd2c29f f4687511 f45a223d 75597fb6
USER [2026-03-26 13:58:24]: Explain in detail the ink modes in EufyMaker. I'm trying to print a poster image, and I don't want to print any white background, only the white on the eagle.

ASSISTANT [2026-03-26 13:58:36]: Based on the interface shown in your screenshot, the **Ink Mode** settings in EufyMaker (likely for a UV printer or similar specialized hardware) determine the order and layering of white ink and color (CMYK) ink.

To achieve your goal of printing the white on the eagle while keeping the background transparent (not printing the white background of the image), you need to understand how the software interprets "white" and how it layers the ink.

#### Understanding the Ink Modes

*   **White > CMYK (Selected):** This is the most common mode for printing on dark or transparent substrates. It prints a layer of white ink first as a "base," then prints the color on top. If your file has a white background, the printer will likely try to print a solid white block under everything.
*   **CMYK:** This prints only the color ink. Any white areas in your image will be treated as "no ink," meaning the eagle's white feathers would simply be the color of the material you are printing on.
*   **Gloss Varnish:** Adds a clear, shiny protective or decorative layer.
*   **White:** Prints only the white ink channel.
*   **CMYK > White:** Used for "second surface" printing (e.g., printing on the back of clear acrylic to be viewed from the front). It prints color first, then covers it with white.
*   **CMYK > White > CMYK:** Creates a double-sided effect on clear materials with a white block-out layer in the middle.
*   **White > CMYK > Gloss Varnish:** A full-stack print including the base, color, and a top gloss coat.

#### How to Print Only the Eagle's White

To print the white feathers of the eagle in `Color Eagle.png` without printing the white rectangular background, you must address the **Source File** and the **Ink Mode** together:

**1. Prepare the File (Crucial Step)**
The printer generally sees "White" in a standard JPG or PNG as a color to be printed. To prevent the background from printing, you should use a PNG with a **transparent background**. You need to remove the white background around the eagle and the text in a photo editor so that only the eagle and text remain on a "checkerboard" transparent layer.

**2. Select the Correct Mode**
Once you have a transparent background file:
*   **Use "White > CMYK":** Because you want the white feathers to be vibrant, the printer needs to use its white ink channel. With a transparent background, the software will only trigger the white ink for the pixels that actually contain data (the eagle and text).
*   **Check "Skip Printing":** If there is an option to "Skip White" or "Ignore Background," ensure it is configured to treat transparency as "no ink."

**3. The "Sticker" or "Customize" Option**
Some versions of this software have a **Sticker** mode that automatically detects the edges of an object and applies white ink only within those bounds. If your file is not perfectly transparent, you might explore the **Customize** menu to see if you can set a "White Ink Limit" or "Spot Color" setting that tells the printer to only use white ink where the CMYK values are above a certain threshold.

#### Summary for your Poster
If you print the `Color Eagle.png` as it currently looks (with a solid white background) using **White > CMYK**, you will get a solid white rectangle on your material. You must **remove the background** from the image first, then use **White > CMYK** to ensure the white feathers of the eagle are printed with actual white ink.

USER [2026-03-26 14:01:14]: Explain in detail the sticker mode in the software EufyMaker in regards to the image that I uploaded to be printed

ASSISTANT [2026-03-26 14:01:24]: In the context of your **EufyMaker** interface and the **Color Eagle.png** you uploaded, **Sticker Mode** is a specialized ink configuration designed to create a "decal" effect. It is particularly useful when you want to print an image onto a clear or dark substrate where you need the image to be opaque and durable, but you don't want to print a full rectangular block of white ink.

#### How Sticker Mode Works with Your Eagle Image

When you select **Sticker** from the Ink Mode dropdown, the software typically automates a three-layer process in a single pass:

1.  **The White Base (Underlay):** The printer first lays down a layer of white ink. In Sticker Mode, the software is usually programmed to "choke" or "shrink" this white layer slightly so that it doesn't peek out from under the edges of the color.
2.  **The CMYK Layer:** It immediately prints the color (the eagle's brown feathers, the flag's red and blue) on top of that white base. This ensures the colors are vibrant and not "muddy" if you are printing on a non-white surface.
3.  **The Edge Detection:** This is the most important part for your request. Sticker mode often uses an internal algorithm to detect the **bounding box of the non-transparent pixels**. 

#### The Problem with Your Current Image (`Color Eagle.png`)

Because your uploaded image has a **solid white background** (it is a flat white rectangle with an eagle in the middle), the software currently sees the entire image as "data." 

*   **In Sticker Mode:** If you print the file as-is, the software will likely treat the entire white rectangle as the "sticker." It will print a solid white base for the whole rectangle, then print the eagle on top. You will end up with a white rectangular "sticker" on your poster material.
*   **The Goal:** You want the "sticker" to be the **shape of the eagle and the text**, not the shape of the paper it's on.

#### How to Use Sticker Mode Correctly for This Poster

To get the result you want—where only the eagle's white feathers and the text are printed—you must follow these steps:

1.  **Transparency is Key:** You must use an image editor to remove the white background from `Color Eagle.png`. The area around the eagle and between the lines of text must be **transparent** (represented by a checkerboard pattern in most editors).
2.  **Software Interpretation:** Once you upload a transparent PNG, **Sticker Mode** will "see" the empty space. It will only lay down the white ink base where there are actual pixels (the eagle and the letters). 
3.  **White on the Eagle:** Because Sticker Mode includes a white base layer, the white feathers of the eagle will be printed using the printer's **White Ink channel**. This makes the white look thick, bright, and "raised" compared to a standard paper print.

#### Summary of Benefits for Your Project
*   **Opacity:** The eagle will look solid and professional, even if the poster material is dark or clear.
*   **No Background:** By using a transparent file in Sticker Mode, the printer will skip the "empty" areas, leaving your poster material untouched around the eagle.
*   **Durability:** Sticker mode often applies a slightly thicker ink limit, which is ideal for posters that might be handled or displayed in high-traffic areas.

**Recommendation:** Before hitting print, check if your software has a "Preview" or "White Channel" view. If you see a solid white square in the preview, you need to fix the transparency of your file first. If you see the shape of the eagle in the white channel, you are ready to print.

USER [2026-03-26 14:02:29]: How do I make the background transparent using Affinity?

ASSISTANT [2026-03-26 14:02:46]: To make the background transparent in Affinity (Photo or Designer), you need to use the **Selection Brush** or **Pen Tool** to isolate the eagle and then delete the white pixels. Since your goal is to print this on a UV printer using "Sticker Mode," having a true transparent background is essential.

Here is the step-by-step process for both Affinity Photo and Affinity Designer:

```visualizer
<div style="display: flex; flex-direction: column; gap: 20px; padding: 1rem; background: var(--color-background-primary); border: 0.5px solid var(--color-border-tertiary); border-radius: var(--border-radius-lg);">
  <div id="step-header" style="display: flex; align-items: center; gap: 12px;">
    <div id="step-number" style="width: 32px; height: 32px; border-radius: 50%; background: var(--color-background-info); color: white; display: flex; align-items: center; justify-content: center; font-weight: 600;">1</div>
    <h3 id="step-title" style="margin: 0; font-size: 18px; color: var(--color-text-primary);">Prepare the Document</h3>
  </div>

  <div id="step-description" style="font-size: 14px; color: var(--color-text-secondary); line-height: 1.5; min-height: 80px;">
    Open your image. Go to <b>Document > Transparent Background</b> (in Designer) or ensure your layer isn't locked. If the background is white, we need to tell Affinity to treat "empty" space as transparent.
  </div>

  <div style="display: flex; justify-content: center; background: var(--color-background-secon

… [3100 chars omitted — full transcript in /home/davec/data/abacus-export/normalized/markdown/33b4f1ed5.md] …


  if (currentStep === 0) {
    prevBtn.style.opacity = "0.5";
    prevBtn.style.cursor = "not-allowed";
  } else {
    prevBtn.style.opacity = "1";
    prevBtn.style.cursor = "pointer";
  }

  const nextBtn = document.getElementById('next-btn');
  if (currentStep === steps.length - 1) {
    nextBtn.innerText = "Finish";
  } else {
    nextBtn.innerText = "Next Step";
  }
}

function nextStep() {
  if (currentStep < steps.length - 1) {
    currentStep++;
    updateUI();
  } else {
    sendPrompt("I have made the background transparent in Affinity. What are the next steps for EufyMaker?");
  }
}

function prevStep() {
  if (currentStep > 0) {
    currentStep--;
    updateUI();
  }
}

updateUI();
</script>
```

#### Pro-Tip for the Eagle's Feathers
When using the **Flood Select Tool** (Magic Wand) in Affinity:
*   **Tolerance:** Set this to around **10-15%**. If it's too high, it will "eat" into the white feathers of the eagle.
*   **Contiguous:** Keep this **ON**. This prevents the tool from selecting the white highlights *inside* the eagle's wings while you are clicking the background *outside* the eagle.

#### Why this matters for EufyMaker
Once you export this as a transparent PNG and load it into EufyMaker:
1.  Select **Sticker Mode**.
2.  The printer will "see" the transparency and **not print anything** in those areas.
3.  It will detect the eagle's shape and print the white ink base **only under the eagle and text**, giving you the clean, professional look you're after.
