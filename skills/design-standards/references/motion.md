> A Bright Coast AI skill, made by Rob Lee. github.com/bright-coast/design-standards
> Copyright 2026 Bright Coast AI. For Bright Coast AI clients and people Bright Coast AI has given this link to. You may build what you find here into your own work; you may not republish or resell the material itself. See LICENSE at github.com/bright-coast/design-standards.

# Motion

The smallest category, but the one where a wrong number is felt by everyone even when nobody can name what’s off.

7 patterns. Use when: animation timing, easing and transitions.

## Animation Timing

An element entering the screen lands best at 200-300ms with an ease-out curve, long enough to read as deliberate motion, short enough not to feel sluggish. Exits should run noticeably faster than their entrance, around 150ms, because something leaving the screen doesn’t need to earn the same attention something new arriving does. Tap/click feedback (a button’s pressed state) needs to register in under 100ms without exception; anything slower reads as lag, not animation. When staggering a list of items into view, roughly 50ms between each item is enough to read as a cascade rather than a delay. A hover response specifically should register around 60ms, and no interaction transition in a dense productivity UI should run past ~150ms or use an overshoot/bounce easing curve. A snappy, no-overshoot response is what makes a tool feel instantly answering rather than animating at you.

To stagger a list in one rule, instead of a hand-set delay on every item, use the CSS function `sibling-index()`, which returns an element’s position among its siblings: `animation-delay: calc(sibling-index() * 100ms)` with the keyframes unchanged. It works for a list of any length, including items added later, with no per-item CSS or JavaScript. It starts at 1, so use `calc((sibling-index() - 1) * 50ms)` when the first item should have no delay. Support is Chrome and Edge 138 and Safari 26.x, with Firefox still missing as of mid-2026, so keep the `--i` variable as the fallback.

Do:
- Tap feedback under 100ms, always
- ~60ms hover response, no overshoot/bounce easing in dense UI
- Stagger with `sibling-index()` where supported, the `--i` variable as the fallback

Avoid:
- Symmetric in/out timing that drags
- A 600ms interface animation: it reads as broken past the 150 to 250ms band

Variant: **Variants held here.** A: entrances land at 200 to 300ms with ease-out. Use when: an element is entering the screen. B: nothing in a dense productivity UI runs past about 150ms, and exits run around 150ms. Use when: the screen is a dense productivity UI, which is this entry’s own wording (Dropdown Design’s 150ms open is variant B). C: interface motion stays in a 150 to 250ms band with 250ms as the shared ceiling. Use when: you want one number for general interface motion. All three are kept on purpose.

Variant: **Errors that must be noticed, an exception.** Default: no overshoot or bounce, and nothing past about 250ms in interface motion (this entry). Exception: an error or alert the person must not miss may use a short shake, three or four small horizontal moves of 4 to 6px over 300 to 400ms, played once when the error appears. Use when: a submit fails or a code is wrong and the eye is elsewhere on the screen. Never loop it, never go past about 400ms (a 500 to 800ms bounce reads as the interface breaking, not as a message), never use it on success or routine states, and under reduced motion drop it and rely on the colour, icon and message. Both are kept on purpose.

Variant: **Stagger spacing, two variants.** Variant A: 30 to 50ms between items, which reads as one cascade. Use when: a list or grid of more than a handful of items, and any working screen; past 80ms on a long list a stagger feels like waiting. Variant B: about 70ms between items (`delay: i × 70ms`), so each element arrives on its own beat. Use when: a short set of hero elements, three to five cards or a headline group, where each arrival is meant to be seen (Easing Curves, entry 03). Both kept on purpose.

Code (CSS):

```css
:root {
  --ease-out: cubic-bezier(0.16, 1, 0.3, 1);
  --dur-tap: 80ms;    /* feedback, never slower than this */
  --dur-enter: 250ms; /* entrances */
  --dur-exit: 150ms;  /* exits run faster than entrances */
}
.btn:active { transform: scale(.97); transition: transform var(--dur-tap) ease-out; }
.modal-enter { animation: fade-up var(--dur-enter) var(--ease-out); }
.modal-exit  { animation: fade-down var(--dur-exit) ease-in; } /* faster than the enter */

.list-item { animation: fade-up 250ms var(--ease-out) backwards; }
.list-item:nth-child(n) { animation-delay: calc(var(--i, 0) * 50ms); } /* ~50ms stagger */

/* CSS-native stagger where supported: no per-item variable, and it works for items added later */
/* sibling-index() starts at 1, so subtract 1 when the first item should have no delay */
@supports (width: calc(sibling-index() * 1px)) {
  .list-item:nth-child(n) { animation-delay: calc((sibling-index() - 1) * 50ms); }
}
/* a shorter version: li { animation: in .4s backwards; animation-delay: calc(sibling-index() * 100ms); }
   @keyframes in { from { opacity: 0; translate: -20px } } ; the --i rule above stays as the fallback */
```

## Card Hover Anatomy

Lift the card itself with real physical weight (roughly 8px of translateY over about 200ms) and animate what’s inside the card (an image scaling up, actions fading in), never the card’s own outer footprint, which would shove neighbouring cards around in a grid. Stagger any actions that reveal on hover roughly 60ms apart so they cascade in rather than popping simultaneously, and scale an inner image inside an `overflow: hidden` frame so the zoom stays contained within the card’s fixed bounds.

Do:
- Scale the image inside an overflow-hidden frame

Avoid:
- Scaling the whole card, shifting neighbours

Code (CSS):

```css
.card { transition: transform 200ms var(--ease-out), box-shadow 200ms; }
.card:hover { transform: translateY(-8px); } /* lifts the card, doesn't resize its footprint */

.card-image-frame { overflow: hidden; border-radius: 8px 8px 0 0; } /* contains the zoom */
.card-image-frame img { transition: transform 300ms var(--ease-out); }
.card:hover .card-image-frame img { transform: scale(1.08); } /* image scales, card footprint doesn't */

.card-actions { display: flex; gap: 8px; }
.card-actions > * { transition: opacity 150ms, transform 150ms; }
.card-actions > *:nth-child(1) { transition-delay: 0ms; }
.card-actions > *:nth-child(2) { transition-delay: 60ms; } /* ~60ms stagger */
```

## Easing Curves

The shape of an easing curve is what the eye actually perceives, even holding distance and total duration constant. Linear motion at constant speed reads as robotic because almost nothing in the physical world moves that way. Ease-out (fast start, gentle stop) is the right default for anything entering the screen, since it mimics how a real object decelerates as it arrives. A small spring overshoot (slightly past the resting position before settling back) adds a satisfying, tactile confirmation feel to success states and toggles. Linear easing is really only appropriate for something that has no start or stop of its own, like a continuously looping spinner.

**Exits ease in.** Something leaving the screen uses ease-in (gentle start, fast finish), the mirror of an entrance: it accelerates away the way a real object does when it leaves, and it is out of sight before the eye settles on it. **Anticipation, kept small.** A tiny wind-up in the opposite direction before a move or a bounce makes motion feel physical, which suits illustration and marketing motion. In product UI keep it to a few pixels or a scale of about 0.97, and only on a deliberate, occasional action such as a launch or a send, never on every button press or menu.

**Three details that make motion feel premium.** **1. Swap linear for a spring:** for example `spring(k 170, c 21)`, a stiffness of 170 and a damping of 21, which settles the way a real object does; in plain CSS, `--ease-spring` below stands in. **2. Stagger:** let each element arrive on its own beat, `delay: i × 70ms`, rather than moving everything at once (the spacing variants are in Animation Timing, entry 01). **3. The tiny stuff:** about 5% overshoot before settling, a touch of motion blur on fast moves, and, optionally, a sound effect that lands with the movement.

Do:
- Ease-out as the default for anything entering
- Ease-in for anything leaving
- Anticipation only as a few pixels of wind-up, on rare deliberate actions
- A spring (stiffness 170, damping 21) in place of linear where the motion should feel physical
- About 5% overshoot, a touch of blur on fast moves, an optional landing sound, on hero and confirmation moments

Avoid:
- Linear easing on UI that starts and stops
- A spring or bounce on a dropdown or menu (fun once, tiring by the tenth time)
- Overshoot, blur or sound on an interaction someone repeats all day

Variant: **Premium flourish versus a snappy tool, two variants.** Variant A: a spring with about 5% overshoot, a touch of motion blur on fast moves and an optional landing sound. Use when: hero sections, onboarding, celebrations, confirmations and other occasional moments meant to be noticed. Variant B: no overshoot and nothing past about 150ms (Animation Timing, variant B). Use when: dense productivity UI, menus, dropdowns and anything someone triggers many times a day. Both kept on purpose.

Code (CSS):

```css
:root {
  --ease-out: cubic-bezier(0.16, 1, 0.3, 1);      /* default for anything entering */
  --ease-in-out: cubic-bezier(0.65, 0, 0.35, 1);  /* for state changes with no clear start/end */
  --ease-spring: cubic-bezier(0.34, 1.56, 0.64, 1); /* slight overshoot, confirmations */
}
.toast-enter { animation: slide-up 250ms var(--ease-out); }
.success-check { animation: pop 400ms var(--ease-spring); } /* overshoots then settles */
.spinner { animation: spin 900ms linear infinite; } /* linear is correct, no start/stop */

/* premium motion: a spring, each element on its own beat, about 5% overshoot, blur only while fast */
/* in a physics library: { type: "spring", stiffness: 170, damping: 21 } */
.hero-item { animation: rise 500ms var(--ease-spring) backwards; animation-delay: calc(var(--i, 0) * 70ms); }
@keyframes rise {
  0%   { translate: 0 40px; opacity: 0; filter: blur(2px); } /* a touch of blur on the fast part */
  60%  { translate: 0 -2px; opacity: 1; filter: blur(0); }   /* about 5% past the 40px move */
  100% { translate: 0 0; }
}
/* optional: play a short landing sound on animationend, never on a routine control */
```

## Scroll-Driven Animations

Native CSS `animation-timeline: scroll()` turns the scrollbar itself into an animation controller with zero JavaScript and zero scroll-listener jank. The browser drives the animation progress directly from scroll position on its own compositor thread. The related `view()` timeline animates an element specifically as it enters and exits the viewport, ideal for scroll-triggered reveals. Pair either with `position: sticky` for effects like a header that shrinks as it pins to the top. A hand-rolled scroll-listener re-implementation of this is strictly worse: it runs on the main thread and is the classic source of janky parallax.

Do:
- `view()` to animate elements as they enter

Avoid:
- Hand-rolled scroll-listener parallax

Code (CSS):

```css
@keyframes fade-in-up { from { opacity: 0; transform: translateY(24px); } to { opacity: 1; transform: none; } }

.reveal-on-scroll {
  animation: fade-in-up linear both;
  animation-timeline: view(); /* progress driven by the element entering the viewport */
  animation-range: entry 0% cover 30%; /* fully in by 30% scrolled into view */
}

.shrinking-header {
  position: sticky; top: 0;
  animation: shrink-header linear both;
  animation-timeline: scroll(); /* driven by the page's own scroll position, zero JS */
}
@keyframes shrink-header { to { padding-block: 8px; font-size: 14px; } }
/* @supports fallback: browsers without support just render the resting (non-shrunk) state */
```

## Motion That Stays Cheap

Interface motion goes wrong in six ways, and the first three are already covered by Animation Timing and Easing Curves: a 600ms animation reads as broken, so keep interface motion in the 150 to 250ms band; linear easing looks mechanical, so use ease-out (fast off the mark, gentle at the end); and a spring on a dropdown is fun once and tiring by the tenth time, so save the bounce for a celebration. The other three are here. **4. Origin.** Set `transform-origin` so a menu grows out of the thing that opened it, instead of fading in from nowhere. **5. Reduced motion.** If the user turned the setting on, give them a fade and never a flight: an `@media (prefers-reduced-motion)` rule that swaps a 300px move for an opacity fade. **6. The jank.** Animating `width` forces a page relayout every frame, so animate `transform` and `opacity` and stay on the compositor. A width from 12% to 100% and `transform: scaleX()` from 0.12 to 1 look identical in a design file, but in a side-by-side test one can run at 60fps and the other at 12 (illustrative figures; real devices vary). Good motion is invisible until it is wrong.

Do:
- `transform-origin` set to the trigger, so a menu grows out of the thing that opened it
- Animate `transform` and `opacity` only, never `width`, `height` or `left`
- `prefers-reduced-motion` swaps the movement for an opacity fade
- Interface motion inside the 150 to 250ms band, ease-out, with the bounce kept for celebrations

Avoid:
- A 600ms animation
- Animating `width` to draw a progress bar
- A 300px fly-in for someone who asked for reduced motion

Code (CSS):

```css
/* 4. origin: grow from the thing that opened it */
.menu { transform-origin: top left; } /* the trigger's corner, not the menu's own centre */
@keyframes menu-in { from { opacity: 0; transform: scale(.95); } to { opacity: 1; transform: none; } }
.menu.open { animation: menu-in 200ms ease-out both; } /* inside the 150 to 250ms band */

/* 5. reduced motion: a fade, never a flight */
@keyframes fly-in  { from { transform: translateX(300px); } to { transform: none; } }
@keyframes fade-in { from { opacity: 0; } to { opacity: 1; } }
.panel { animation: fly-in 200ms ease-out both; }
@media (prefers-reduced-motion: reduce) {
  .panel { animation-name: fade-in; } /* swap the 300px move for an opacity fade */
}

/* 6. the jank: animate transform and opacity, stay on the compositor */
.bar { width: 100%; transform-origin: left; }
.bar.loading { animation: fill 1.2s ease-out both; }
@keyframes fill { from { transform: scaleX(.12); } to { transform: scaleX(1); } } /* not width: 12% to 100%, which relayouts every frame */
```

## View Transitions

The View Transitions API morphs one state into another with no animation library. **A card becomes a page:** give the card image and the page header the same `view-transition-name`; the browser snapshots the old and new states and interpolates size, position and corner radius (in the demo width 379 to 1080px, top 201 to 64px, radius 15 to 0px). In a single-page app, one `document.startViewTransition()` call wraps the DOM update. **Every row, its own name:** give each list item a unique name and sorting or filtering slides every row with no animation code; one item, one name, because a duplicate name throws an InvalidStateError and the transition is skipped.

**A theme toggle that spreads:** animate `::view-transition-new(root)` with a clip-path circle that grows from the click position, a circular wipe in one rule (600ms in the demo). **A modal born from its button:** the button holds the name, and on open the name moves to the dialog, so it grows out of the place that was tapped instead of fading in from nowhere. **Across real page loads:** `@view-transition { navigation: auto; }` on both pages gives the same morph on a multi-page site with no framework (Chrome 126+, Safari 18.2+); without support the page swaps instantly, so nothing breaks. Respect reduced motion by turning the animations off under `prefers-reduced-motion`.

Do:
- One shared name on the two states that should morph
- A unique name per list row
- Modals grow from the button that opened them
- Instant swap as the fallback, reduced motion honoured

Avoid:
- An animation library for a morph the browser can do
- Two elements sharing one name on the same page

Code (CSS + JS):

```css
.card img, .page header { view-transition-name: hero; } /* same name, two snapshots */
document.startViewTransition(() => showPage()); // SPA: wrap the DOM update

li { view-transition-name: var(--trip); } /* <li style="--trip: trip-1">, one item, one name */

::view-transition-new(root) { animation: reveal 600ms; }
@keyframes reveal { from { clip-path: circle(0 at var(--x) var(--y)); } } /* --x, --y = click position */

btn.style.viewTransitionName = "share";
document.startViewTransition(() => {
  btn.style.viewTransitionName = "none";
  dialog.style.viewTransitionName = "share"; // the name moves to the dialog
  dialog.showModal();
});

@view-transition { navigation: auto; } /* on both pages: cross-document, no framework */
@media (prefers-reduced-motion: reduce) { ::view-transition-group(*) { animation: none; } }
```

## Small Transitions Worth Asking For

Generated interfaces rarely include these unless someone asks for them by name. Each one shows what just happened or what is about to happen, and that is what earns it a place. The numbers are starting points; tune them by eye.

**On controls.** **1. Toggle squash:** the knob stretches by about a third while it slides, then lands round. **2. Hold to confirm:** the fill grows while the button is held and drains back the moment it is let go, which makes deletes safer (see Destructive Actions). **3. Magnetic button:** the button leans a few pixels towards the cursor and its label leans slightly further. **4. Tab pill glide:** the front edge of the active pill moves first and the back edge catches up, so the pill stretches in the direction of travel.

**On loading and opening.** **5. Skeleton handoff:** the shimmer sweep itself uncovers the real content, with no hard swap. **6. Button to progress:** the button becomes the progress bar, then turns back into the button. **7. Origin-aware menu:** the menu grows out of the button that opened it. **8. Search expand:** the search icon slides aside as it unrolls into the field.

**On play.** **9. Velocity tilt:** the value bubble on a slider swings with the speed of the drag and settles upright when the drag stops. **10. Liquid heart:** a like fills as a glass does, sloshes once and settles. These two and the magnetic button are decoration, so spend them on one moment and never on a control people use all day.

Do:
- Choose the one or two that explain something on this screen
- Animate `transform`, `opacity` and `clip-path` so the motion stays smooth
- Reduced motion gets the end state straight away
- Hold to confirm also works from the keyboard, with the key held down

Avoid:
- All ten on one page
- A magnetic pull on touch screens, where there is no cursor to lean towards
- A button that loses its accessible name while it is a progress bar

Note: **Craft, not a checklist.** Nine of these ten can be removed and the screen still works. Origin-aware menus are the exception, and worth doing everywhere (Motion That Stays Cheap, entry 05).

Code (CSS + JS):

```css
/* 1. toggle squash: stretched in the middle, round at the end */
@keyframes knob-on { 50% { transform: translateX(10px) scaleX(1.3); } 100% { transform: translateX(20px); } }

/* 2. hold to confirm: slow to fill, quick to drain */
.hold::before { transform: scaleX(0); transform-origin: left; transition: transform 200ms ease-out; }
.hold:active::before { transform: scaleX(1); transition: transform 800ms linear; }

/* 4. tab pill glide: the leading edge is quicker than the trailing edge (moving right) */
.pill { clip-path: inset(0 var(--right) 0 var(--left) round 8px); transition: --right 180ms ease-out, --left 300ms ease-out; }
@property --left { syntax: "<length>"; inherits: false; initial-value: 0px; }
@property --right { syntax: "<length>"; inherits: false; initial-value: 0px; }

/* 5. skeleton handoff: content uncovered by the same sweep */
.content.ready { animation: uncover 500ms ease-out; }
@keyframes uncover { from { clip-path: inset(0 100% 0 0); } to { clip-path: inset(0); } }

// 3. magnetic button: mouse only, a few pixels, the label slightly further
if (matchMedia('(hover: hover) and (prefers-reduced-motion: no-preference)').matches) {
  wrap.onpointermove = (e) => {
    const r = wrap.getBoundingClientRect(); // measure the still wrapper, not the moving button
    const x = (e.clientX - r.left - r.width / 2) * 0.12;
    btn.style.transform = `translateX(${x}px)`;
    label.style.transform = `translateX(${x * 0.5}px)`;
  };
  wrap.onpointerleave = () => { btn.style.transform = label.style.transform = ''; };
}

@media (prefers-reduced-motion: reduce) { .knob, .pill, .content.ready { animation: none; transition: none; } }
```
