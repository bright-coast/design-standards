---
id: phone-375
title: Phone Check at 375px
category: visual
order: 29
---
## Rule
<p>A layout that fits the laptop breaks in five predictable spots on a 375px phone, and each has a one-line fix. <strong>Tables:</strong> six columns at 375px hide status and deadline behind a swipe, so under 640px each row becomes a card (ID, status chip, needed by, cost, approver). <strong>Big numbers:</strong> a 48px figure wraps in a narrow card and its plus sign lands alone on a line, so keep amounts on one line (nowrap, tabular digits) and cap the size at about 30px on a phone. <strong>Inputs:</strong> under 16px, iOS Safari zooms the page when the field is tapped, so inputs are 16px on phones, with the right keyboard per field (inputmode, autocomplete, enterkeyhint).</p>
<p><strong>Touch targets:</strong> thumbs miss 28px buttons, so touch screens get 44px targets, scoped to a coarse pointer so a mouse keeps the dense layout. <strong>Bottom bar:</strong> a fixed bottom bar slides under the home indicator and covers the last row, so pad it with the safe area inset and leave room under the content. Make it a habit to check every screen at 375px before calling a layout done.</p>
<p><strong>Three more checks.</strong> Any horizontal row of steps, chips, tabs or badges either wraps or scrolls inside its own region, and never pushes the page wider than the screen. Full-height layouts use <code class="tok">100dvh</code>, not <code class="tok">100vh</code> or <code class="tok">h-screen</code>, because a phone browser&rsquo;s bar comes and goes and <code class="tok">100vh</code> leaves the bottom of the layout hidden behind it. A label and a value that do not fit on one line stack, with the label above the value, rather than squeezing both into a cramped row.</p>
<p><strong>Which viewport unit.</strong> <code class="tok">100vh</code> on a phone is the height with the browser bars hidden, so it is too tall when they show. Keep it only as a fallback line. <code class="tok">100svh</code> is the height with the bars showing and never changes: use it when everything must fit, such as a hero with its button. <code class="tok">100dvh</code> follows the bars as they move: use it to fill the screen in an app layout, and expect the content to shift while scrolling. Use <code class="tok">min-height</code> rather than <code class="tok">height</code>, so content can grow. Use <code class="tok">width: 100%</code>, not <code class="tok">100vw</code>, which is 15 to 17px too wide wherever a classic scrollbar shows. Then open the keyboard on a real phone and check that the main button can still be reached.</p>
## Do
- Under 640px, table rows become cards
- Big figures on one line, capped at about 30px
- Inputs at 16px with the right keyboard
- 44px targets on a coarse pointer only
- Safe-area padding under a fixed bottom bar
- Rows of steps, chips, tabs or badges that wrap or scroll in their own region
- <span>Full-height layouts at <code class="tok">100dvh</code></span>
- A label above its value when the two do not fit on one line
- 100svh when it must fit, 100dvh when it must fill, 100vh only as the fallback
- min-height, so a full-height section can grow
- The main button checked with the keyboard open
## Avoid
- A six-column table squeezed into 375px
- 14px inputs that make iOS zoom
- A fixed bar covering the last row
- <span><code class="tok">100vh</code> or <code class="tok">h-screen</code> on a full-height layout</span>
- A row of chips or tabs that makes the whole page scroll sideways
- 100vw on a full-width section
## Extra: variant-note
<div class="variant-note"><b>Table-to-card breakpoint, two values.</b> This entry uses a 640px media query; the phone-table rules under Data Table (Interaction, entry 08) use a container query at about 700px. Both are demo numbers. Use the media query when the table spans the page; use the container query when the same table appears in panels of different widths.</div>
## Code: CSS + HTML
<pre><code>@media (max-width: 640px) { .table-wide { display: none; } .row-cards { display: grid; gap: 8px; } } <span class="cm">/* under 640px: cards */</span>
.kpi-value { white-space: nowrap; font-variant-numeric: tabular-nums; font-size: 30px; } <span class="cm">/* one line, capped */</span>
input, select, textarea { font-size: 16px; } <span class="cm">/* under 16px, iOS Safari zooms in */</span>
&lt;input inputmode="numeric" autocomplete="cc-number" enterkeyhint="next"&gt;
@media (pointer: coarse) { button, .tap { min-height: 44px; } } <span class="cm">/* touch only; a mouse stays dense */</span>
.bottom-bar { position: fixed; bottom: 0; padding-bottom: env(safe-area-inset-bottom); }
main { padding-bottom: calc(64px + env(safe-area-inset-bottom)); } <span class="cm">/* room below the last row */</span>
<span class="cm">&lt;!-- env() insets need &lt;meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover"&gt; --&gt;</span></code></pre>
