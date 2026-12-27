---
id: visual-balance
title: Visual Balance
category: visual
order: 41
---
## Rule
<p>A layout has weight, and the eye notices when it tips. Weight comes from size, darkness, strong colour and distance from the centre. Balance the weights, not the number of elements: one dark panel can outweigh six pale ones.</p>
<p><strong>Working rules.</strong> A small bright accent can balance a grey block three to four times its size. It works like a lever, so an element twice as far from the centre needs about half the weight. Fold the screen in half in your head: neither half should carry more than about 60% of the dark mass. Put slightly more of the mass in the lower half, so the screen feels grounded rather than top heavy.</p>
<p><strong>How to test it.</strong> Blur a screenshot, or squint. If one side goes dark and the other goes empty, move or lighten something. These numbers are guides for judging by eye, not something to calculate, and an app with a dark sidebar is a familiar exception: people read the sidebar as a frame around the page and judge the content area by itself.</p>
## Do
- Weight judged by size, darkness, colour and distance from the centre
- A small accent used to balance a large quiet block
- No half with more than about 60% of the dark mass
- A blur or squint test before calling a layout done
## Avoid
- Balancing by counting elements
- All the heavy blocks on one side with nothing to answer them
## Code: CSS
<pre><code><span class="cm">/* Dev only: blur the page and look for a dark side */</span>
body.balance-check { filter: blur(12px) grayscale(1); }
body.balance-check::after { <span class="cm">/* the fold line */</span>
  content: ""; position: fixed; inset: 0 auto 0 50%; width: 1px; background: red;
}</code></pre>
