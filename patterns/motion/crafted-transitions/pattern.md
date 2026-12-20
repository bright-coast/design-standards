---
id: crafted-transitions
title: Small Transitions Worth Asking For
category: motion
order: 7
---
## Rule
<p>Generated interfaces rarely include these unless someone asks for them by name. Each one shows what just happened or what is about to happen, and that is what earns it a place. The numbers are starting points; tune them by eye.</p>
<p><strong>On controls.</strong> <strong>1. Toggle squash:</strong> the knob stretches by about a third while it slides, then lands round. <strong>2. Hold to confirm:</strong> the fill grows while the button is held and drains back the moment it is let go, which makes deletes safer (see <a href="#lp-destructive">Destructive Actions</a>). <strong>3. Magnetic button:</strong> the button leans a few pixels towards the cursor and its label leans slightly further. <strong>4. Tab pill glide:</strong> the front edge of the active pill moves first and the back edge catches up, so the pill stretches in the direction of travel.</p>
<p><strong>On loading and opening.</strong> <strong>5. Skeleton handoff:</strong> the shimmer sweep itself uncovers the real content, with no hard swap. <strong>6. Button to progress:</strong> the button becomes the progress bar, then turns back into the button. <strong>7. Origin-aware menu:</strong> the menu grows out of the button that opened it. <strong>8. Search expand:</strong> the search icon slides aside as it unrolls into the field.</p>
<p><strong>On play.</strong> <strong>9. Velocity tilt:</strong> the value bubble on a slider swings with the speed of the drag and settles upright when the drag stops. <strong>10. Liquid heart:</strong> a like fills as a glass does, sloshes once and settles. These two and the magnetic button are decoration, so spend them on one moment and never on a control people use all day.</p>
## Do
- Choose the one or two that explain something on this screen
- Animate <code class="tok">transform</code>, <code class="tok">opacity</code> and <code class="tok">clip-path</code> so the motion stays smooth
- Reduced motion gets the end state straight away
- Hold to confirm also works from the keyboard, with the key held down
## Avoid
- All ten on one page
- A magnetic pull on touch screens, where there is no cursor to lean towards
- A button that loses its accessible name while it is a progress bar
## Extra: caveat-box
<div class="caveat-box"><b>Craft, not a checklist.</b> Nine of these ten can be removed and the screen still works. Origin-aware menus are the exception, and worth doing everywhere (Motion That Stays Cheap, entry 05).</div>
## Code: CSS + JS
<pre><code><span class="cm">/* 1. toggle squash: stretched in the middle, round at the end */</span>
@keyframes knob-on { 50% { transform: translateX(10px) scaleX(1.3); } 100% { transform: translateX(20px); } }

<span class="cm">/* 2. hold to confirm: slow to fill, quick to drain */</span>
.hold::before { transform: scaleX(0); transform-origin: left; transition: transform 200ms ease-out; }
.hold:active::before { transform: scaleX(1); transition: transform 800ms linear; }

<span class="cm">/* 4. tab pill glide: the leading edge is quicker than the trailing edge (moving right) */</span>
.pill { clip-path: inset(0 var(--right) 0 var(--left) round 8px); transition: --right 180ms ease-out, --left 300ms ease-out; }
@property --left { syntax: "&lt;length&gt;"; inherits: false; initial-value: 0px; }
@property --right { syntax: "&lt;length&gt;"; inherits: false; initial-value: 0px; }

<span class="cm">/* 5. skeleton handoff: content uncovered by the same sweep */</span>
.content.ready { animation: uncover 500ms ease-out; }
@keyframes uncover { from { clip-path: inset(0 100% 0 0); } to { clip-path: inset(0); } }

<span class="cm">// 3. magnetic button: mouse only, a few pixels, the label slightly further</span>
<span class="kw">if</span> (matchMedia(<span class="str">'(hover: hover) and (prefers-reduced-motion: no-preference)'</span>).matches) {
  wrap.onpointermove = (e) =&gt; {
    <span class="kw">const</span> r = wrap.getBoundingClientRect(); <span class="cm">// measure the still wrapper, not the moving button</span>
    <span class="kw">const</span> x = (e.clientX - r.left - r.width / <span class="num">2</span>) * <span class="num">0.12</span>;
    btn.style.transform = `translateX(${x}px)`;
    label.style.transform = `translateX(${x * <span class="num">0.5</span>}px)`;
  };
  wrap.onpointerleave = () =&gt; { btn.style.transform = label.style.transform = <span class="str">''</span>; };
}

@media (prefers-reduced-motion: reduce) { .knob, .pill, .content.ready { animation: none; transition: none; } }</code></pre>
