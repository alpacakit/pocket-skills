## Making screen images

`scripts/annotate.mjs` crops screenshots and draws red boxes and labels so the reader's eye lands directly on what changed or differs. It works on any PNG and needs only Node 18.3 or later, with nothing to install.

### Crop for the width the reader sees

A full-screen capture shrinks inside a report, chat window, or phone screen until its text can no longer be read without zooming. Crop around each changed area so the text inside reads clearly at the width where the reader will view it.

- **Changes far apart:** split them into separate cropped images rather than squeezing the whole screen into one unreadable picture. Keep the full screenshot separately when the reader also needs overall placement.
- **Reporting a change to an existing screen:** show the current state with red boxes and short labels on what changed. If the working tool has version comparison, save the prior screen as an earlier version so the reader can compare before and after there instead of duplicating a full-screen before/after pair in the report. If the tool has no version comparison or no prior version was saved, crop before (unmarked) and after (marked) to the same area and stack them vertically.
- **Comparing choices in a question:** crop every choice to one shared area, and box only what differs between them (an unchanged baseline can stay unmarked).

### Running `annotate.mjs`

1. Capture each screen at full size with what this environment has: browser automation for a web page, the OS screenshot command for a desktop app (on macOS `screencapture -l <window id>`), or the simulator's screenshot command for a phone app. For an option not built yet, apply its look to the real screen (in the page, a test build, or a mock) and capture that; never draw a screen by hand. Record each change's coordinates in screenshot pixels or in CSS pixels from the page (`getBoundingClientRect()`).
2. Write a spec next to the screenshots. When a report has separated change areas, write one spec per area so each crop stays readable. A label uses the same words the text uses for that area or step, in a few words (about 24 characters, or 12 wide CJK ones), for example `Review · green`.

   Change report (one marked crop):

   ```json
   {
     "scale": 2,
     "images": [
       {
         "input": "after.png",
         "output": "header-spacing.png",
         "marks": [{ "x": 40, "y": 120, "width": 160, "height": 28, "label": "Spacing 16px" }]
       }
     ]
   }
   ```

   Choice comparison (or before/after when no version comparison exists):

   ```json
   {
     "scale": 2,
     "images": [
       { "input": "now.png", "output": "q1-now.png", "marks": [] },
       {
         "input": "opt1.png",
         "output": "q1-opt1.png",
         "marks": [{ "x": 40, "y": 120, "width": 160, "height": 28, "label": "Name" }]
       }
     ]
   }
   ```

   `scale` multiplies every coordinate (2 for CSS pixels on a 2x screenshot). Without `crop`, the area covers every box and label of every image in that spec plus `pad` (default 24); give `crop` (`x`, `y`, `width`, `height`) to widen or fix the framing yourself. A label sits above its box, or below it when there is no room. Labels may be in any language: the script picks, from the fonts installed on the computer, ones that have the label's characters. Set `lang` (a BCP 47 tag such as `zh-CN`, `ja`, `ko`) when the labels contain Chinese characters, so they take that region's forms.
3. Run `node <this skill's folder>/scripts/annotate.mjs spec.json`. It prints JSON with the output files, the cropped `area` (`x`, `y`, `width`, `height` in screenshot pixels, which can also link a focused image back to the full screenshot when the tool supports it), and the fonts used. `--color` (default `#e0242a`), `--font-size` (default 13), and `--stroke` (default 3) change the look; keep the defaults unless the screen makes red or the size hard to see.
4. Open every output at the width the reader will see (about 280 px when the tool's width is unknown) and check that the text inside reads without zooming, the box sits on the change, the label does not hide it, and compared images share the same area.

Windows and macOS have fonts for most scripts; on Linux, labels need fonts for their script (for example the Noto families), or characters show as boxes. Emoji in Apple's color format cannot be drawn, so leave emoji out of labels. When Node is not available, capture just the area around the change without marks, and let the bullets and `◀` carry the difference.
