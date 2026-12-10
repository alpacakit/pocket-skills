## Making screen images

`scripts/annotate.mjs` crops every choice's screenshot to one shared area and draws the red boxes and labels on it, so the user's eye lands on the change. It works on any PNG, whatever captured it, and needs only Node 18.3 or later: nothing to install.

1. Capture each choice at full size with what this environment has: browser automation for a web page, the OS screenshot command for a desktop app (on macOS `screencapture -l <window id>`), the simulator's screenshot command for a phone app. For an option that is not built yet, apply its look to the real screen (in the page, a test build, a mock) and capture that; never draw a screen by hand. Record where each change is, in the screenshot's coordinates or in CSS pixels from the page (`getBoundingClientRect()`).
2. Write a spec next to the screenshots. Box only what differs between the compared choices; an unchanged reference can be left unmarked. A label uses the same words the text uses for that area or step, in a few words (about 24 characters, or 12 wide CJK ones), for example `Review · green`.

   ```json
   {
     "scale": 2,
     "images": [
       { "input": "now.png", "output": "q1-now.png", "marks": [] },
       { "input": "opt1.png", "output": "q1-opt1.png",
         "marks": [{ "x": 40, "y": 120, "width": 160, "height": 28, "label": "Name" }] }
     ]
   }
   ```

   `scale` multiplies every coordinate (2 for CSS pixels on a 2x screenshot). Without `crop`, the shared area is every box and label of every image plus `pad` (default 24); give `crop` (`x`, `y`, `width`, `height`) to fix it yourself. A label sits above its box, or below it when there is no room. Labels may be in any language: the script picks, from the fonts installed on the computer, ones that have the label's characters. Set `lang` (a BCP 47 tag such as `zh-CN`, `ja`, `ko`) when the labels contain Chinese characters, so they take that region's forms.
3. Run `node <this skill's folder>/scripts/annotate.mjs spec.json`. It prints the output files, the area, and the fonts used. `--color` (default `#e0242a`), `--font-size` (default 13), and `--stroke` (default 3) change the look; keep the defaults unless the screen makes red or the size hard to see.
4. Open every output and check that the box sits on the change, the label does not hide it, and every choice shows the same area.

Windows and macOS have fonts for most scripts; on Linux, labels need fonts for their script (for example the Noto families), or characters show as boxes. Emoji in Apple's color format cannot be drawn, so leave emoji out of labels. When Node is not available, capture just the area around the change without marks, and let the bullets and `◀` carry the difference.
