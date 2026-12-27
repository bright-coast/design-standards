---
id: icon-rules
title: Icon Design Rules
category: visual
order: 12
---
## Rule
<p>A round or organic icon shape needs to sit slightly larger than a square one to read as the same optical size. This is the same overshoot correction typography uses for round letterforms like O against flat ones like H. Snap every icon to a fixed grid (typically 24px) with one consistent stroke weight across the whole set, and give every icon a fixed bounding box even as the internal shape varies, so a row of mixed icons stays visually aligned. Mixing filled and outline styles within the same icon set at random reads as an inconsistent, unfinished system.</p>
<p><strong>Live area, caps and joins.</strong> Inside the 24px box, draw within a live area of about 20px, leaving 2px of padding so strokes and round shapes have room to overshoot. One stroke width goes with one cap and one join style for the whole set (round caps and round joins, for example), never round on some icons and square on others. <strong>Snap to whole pixels:</strong> keep coordinates on whole numbers so lines render sharp; with an odd stroke width (1px or 3px) place the line on a half pixel (x = 12.5) so the stroke fills whole pixels rather than blurring across two. <strong>Few sizes, matched to text:</strong> use three icon sizes at most, each paired with a text size, for example 16px icons beside 12 to 14px text, 20px beside 15 to 16px text and 24px beside 18 to 20px text. Optical centring of asymmetric glyphs and icon alignment to a label&rsquo;s cap height are in Optical Corrections.</p>
<p><strong>How much bigger.</strong> Type designers draw a round O 1 to 3% taller than a flat H. Icon grids do the same: in a 24px box, a square fills about 18px and a circle about 20px. Triangles lose the most, so a play icon is drawn larger than the stop square beside it. Balance a row of logos by their visual area, never by equal height or equal width. Beside square app icons, round avatars need about 10% more size to look equal.</p>
<p><strong>Choosing a set.</strong> Use one icon set per product. The popular default set in a component library is a safe choice, but it is also why many products look alike. Matching the stroke to the weight of the text beside it makes any set look as if the same hand drew the icons and the words. A set with several weights can use its regular weight in the product and a richer one on the marketing pages.</p>
## Do
- Snap to a fixed grid, one stroke weight
- One cap and join style across the whole set
- Three icon sizes at most, each paired with a text size
- In a 24px box, squares at about 18px and circles at about 20px
- Logos in a row balanced by area
- One set per product, its stroke matched to the text weight
## Avoid
- Mixing fill and outline styles at random
- Fractional coordinates that blur a 1px stroke across two pixels
- A row of logos forced to the same height
## Code: CSS
<pre><code>.icon {
  width: 24px; height: 24px; <span class="cm">/* fixed bounding box for every icon in the set */</span>
  stroke-width: 1.5px; <span class="cm">/* one consistent stroke weight, never mixed per-icon */</span>
  stroke-linecap: round; stroke-linejoin: round; <span class="cm">/* one cap and join style for the set */</span>
}
.icon-sm { width: 16px; height: 16px; } <span class="cm">/* beside 12 to 14px text */</span>
.icon-md { width: 20px; height: 20px; } <span class="cm">/* beside 15 to 16px text */</span>
.icon-lg { width: 24px; height: 24px; } <span class="cm">/* beside 18 to 20px text */</span></code></pre>
<pre style="margin-top:6px;"><code><span class="cm">/* round/organic icon shapes overshoot the grid slightly to read as the same size */</span>
.icon-circle { transform: scale(1.06); } <span class="cm">/* optical size-match against square icons */</span>
<span class="cm">/* pick ONE style system-wide: filled OR outline, never both mixed in one set */</span></code></pre>
