---
id: color-system-vs-random-hex
title: Color System, Not Random Hex
category: visual
order: 20
---
## Rule
<p>A UI built from independently-picked hex values (a pink here, a yellow there) reads as amateur even when each individual color looks fine in isolation, because nothing ties them together. A UI built from one generated color system, a single base hue expanded into a tonal scale (e.g. 50/100/200&hellip;900 lightness steps), reads as deliberate, because every shade on screen is provably related to every other shade. <strong>Scope:</strong> this is the principle, not a generation method. The principle (a systematic tonal scale over ad hoc hex picks) is well-established and safe to apply; how the scale is generated is a separate choice.</p>
<p><strong>Three deliberate harmonies.</strong> When a palette needs more than one hue, pick it from a harmony rather than by eye. <strong>Monochromatic:</strong> one hue in several lightnesses, the calmest and the default for product UI. <strong>Complementary:</strong> two hues opposite on the colour wheel (blue and orange), one dominant and the other kept for a small accent, which gives the strongest contrast. <strong>Analogous:</strong> three neighbouring hues (blue, indigo, violet), which reads harmonious and suits illustration and marketing surfaces. Each chosen hue still gets its own tonal scale.</p>
<p><strong>A grey scale that holds.</strong> Count the greys in the stylesheet; it is often more than nine. <strong>1.</strong> Keep 9 to 11 steps, from 50 to 900, with no one-off values. <strong>2.</strong> Space the steps by perceived lightness (OKLCH), not by equal jumps in the hex value. <strong>3.</strong> Merge any grey less than 3 points of lightness from a step. <strong>4.</strong> Tint the greys with 2 to 4% of the brand hue. <strong>5.</strong> Give each step one job: surfaces, borders, secondary text, primary text. <strong>6.</strong> Secondary text must pass 4.5:1 on the darkest surface it can sit on. <strong>7.</strong> For dark mode, choose steps again instead of flipping the scale: page 900, cards 800, text 100. On photos and coloured banners, use borders with alpha, since no solid grey suits every background.</p>
## Do
- One base hue expanded into a tonal scale
- Extra hues chosen from a harmony: monochromatic, complementary or analogous
- 9 to 11 greys spaced by perceived lightness, each with one job
- Greys tinted with 2 to 4% of the brand hue
- Near-duplicate greys merged into the nearest step
## Avoid
- Independently-picked hex values with no shared relationship
- A light scale flipped upside down for dark mode
## Code: CSS
<pre><code><span class="cm">/* one base hue, scaled, not independently-picked accent colors */</span>
:root {
  --blue-50:  #E6EAF7;  --blue-100: #B3C0E8;  --blue-300: #3B5BDB;
  --blue-500: #0F339D;  --blue-700: #0B2675;  --blue-900: #06143D;
}
<span class="cm">/* one hue, many steps: every shade is related to every other */</span>
<span class="cm">/* extend the scale by adding steps, not new hues */</span></code></pre>
