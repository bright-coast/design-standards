---
id: visual-center
title: The Visual Centre
category: visual
order: 39
---
## Rule
<p>The middle of a box and the place that looks like the middle are not the same. The visual centre sits a little above the real one, so a block placed at exactly 50% looks as if it is sinking. The empty space underneath reads as ground.</p>
<p><strong>Five placements.</strong> <strong>1. A lone block</strong> (an empty state, a message on an empty page): lift it by about 5% of the container&rsquo;s height. <strong>2. A dialog:</strong> put its centre about 45% from the top, not 50%. <strong>3. A triangle</strong> (a warning sign): it balances one third up from its base, so line that point up with the centre of its box, which moves the triangle up by about one sixth of its height. <strong>4. A framed picture:</strong> give the bottom margin more room than the top, for example 40px above and 56px below. <strong>5. A launch screen:</strong> set the logo just above the middle, at about 46%.</p>
<p><strong>When not to lift.</strong> The lift is for one block alone in a tall space. Keep exact centring inside small controls (a label in a button, an icon in a 40px square), where a 5% shift is under a pixel or two and simply looks like an error, and in rows, where neighbours need to line up. On a phone with the keyboard open, a dialog has to fit the space that is left before it can be placed nicely in it. Sideways nudges for play icons are in <a href="#lp-optical-corrections">Optical Corrections</a>.</p>
## Do
- A lone block lifted by about 5% of the container height
- A dialog centred about 45% from the top
- A triangle lined up one third above its base
- More margin below a framed picture than above it
- A launch logo at about 46%
## Avoid
- An empty state at exactly 50%, which looks low
- The lift applied inside buttons, rows or other small controls
## Code: CSS
<pre><code>.empty { min-height: 100%; display: grid; grid-template-rows: 9fr auto 11fr; } <span class="cm">/* spare space splits 45 above, 55 below */</span>
.empty > * { grid-row: 2; justify-self: center; }

.dialog { position: fixed; left: 50%; top: 45%; transform: translate(-50%, -50%); max-height: 85dvh; overflow: auto; }
.warning-icon svg { transform: translateY(-16.7%); } <span class="cm">/* one sixth of the triangle height, when the drawing fills its box */</span>
.framed { padding: 40px 40px 56px; }</code></pre>
