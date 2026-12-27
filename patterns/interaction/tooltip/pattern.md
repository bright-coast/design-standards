---
id: tooltip
title: Tooltip Design
category: interaction
order: 22
---
## Rule
<p>A 300ms delay before a hover tooltip appears stops it firing on every accidental cursor graze. Anchor it to its trigger with an arrow, since a floating label with no arrow above a row of icons leaves people guessing which element it describes. Flip to the opposite side near a viewport edge so it never clips off-screen, and make it dismissible from every direction: mouse-leave, Escape, blur, and an outside tap. Keep the copy tight: cap the width around 300px and hold it to one sentence.</p>
<p>Show the same content on keyboard focus, not only on hover, so someone tabbing through the page gets it too. Make it add something the label does not already say: a tooltip reading Delete on a button labelled Delete is noise, while Deletes the file for everyone in the workspace earns its place.</p>
<p>Where an action has a keyboard shortcut, repeat it in the tooltip, right-aligned in a muted key cap (Bold, Cmd+B), so every hover teaches the faster path (<a href="#lp-keyboard-shortcuts">Keyboard Shortcuts</a>).</p>
<p><strong>Leaving, moving on and touch.</strong> Close about 100ms after the pointer leaves, so a small slip does not make it flicker. Once one tooltip is open, the next icon in the same toolbar shows its own at once, with no second wait. Sit the tooltip 6 to 8px from its trigger, and flip it so it never covers that trigger. Let the pointer move onto the tooltip without it closing. Touch screens have no hover, so nothing essential can live only in a tooltip: put it on the page.</p>
## Do
- ~300ms delay before showing, arrow-anchored
- Dismissible via mouse-leave, Esc, and outside tap
- The same tooltip on keyboard focus as on hover
- The action&rsquo;s shortcut repeated in its tooltip
- A close delay of about 100ms, and no delay between neighbouring icons
- 6 to 8px between the tooltip and its trigger
## Avoid
- Documentation-length copy crammed into one tooltip
- A tooltip that repeats the control&rsquo;s own label
- Essential information that exists only on hover
## Extra: variant-note
<div class="variant-note"><b>Hover delay, two variants.</b> Variant A: about 300ms (this entry). Use when: icon-only controls, where the tooltip is the label people need. Variant B: about 500ms. Use when: labelled controls where the tooltip only adds a shortcut or a detail, so it stays out of the way of people who already know it. Both kept on purpose.</div>
## Extra: variant-note
<div class="variant-note"><b>How much text, two variants.</b> Variant A: a label and a shortcut only, about 240px wide at 13px, with anything longer moved to a popover. Use when: icon toolbars and dense tools. Variant B: up to one short sentence, about 300px wide (this entry). Use when: one consequence has to be explained, such as who is affected by a delete. Both kept on purpose.</div>
## Code: JS
<pre><code><span class="kw">let</span> showTimer;
trigger.addEventListener(<span class="str">'mouseenter'</span>, () => {
  showTimer = setTimeout(() => positionAndShow(trigger, tooltip), <span class="num">300</span>);
});
trigger.addEventListener(<span class="str">'mouseleave'</span>, () => { clearTimeout(showTimer); hide(tooltip); });

<span class="kw">function</span> <span class="fn">positionAndShow</span>(trigger, tooltip) {
  <span class="kw">const</span> rect = trigger.getBoundingClientRect();
  <span class="kw">const</span> clipsRight = rect.right + tooltip.offsetWidth > window.innerWidth;
  tooltip.dataset.side = clipsRight ? <span class="str">'left'</span> : <span class="str">'right'</span>; <span class="cm">// flips near an edge</span>
  tooltip.classList.add(<span class="str">'show'</span>);
}
document.addEventListener(<span class="str">'keydown'</span>, (e) => { <span class="kw">if</span> (e.key === <span class="str">'Escape'</span>) hide(tooltip); });</code></pre>
