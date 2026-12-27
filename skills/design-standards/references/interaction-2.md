> A Bright Coast AI skill, made by Rob Lee. github.com/bright-coast/design-standards
> Copyright 2026 Bright Coast AI. For Bright Coast AI clients and people Bright Coast AI has given this link to. You may build what you find here into your own work; you may not republish or resell the material itself. See LICENSE at github.com/bright-coast/design-standards.

# Interaction

The mechanics of clicking, dragging, and typing through a screen, the largest category, and the one most directly reusable across products, from an existing app to a brand-new build.

File 2 of 2: 18 of the 40 Interaction patterns. Use when: buttons, menus, tables, dialogs, drawers, drag and drop, keyboard and touch behaviour.

In this part: Chat UI System; Interactive State & Affordance; Click Target Sizing; Action Priority; Time-Block Dragging; Calendar Week View; Voice Message Recorder; Primary Button Anatomy; Before You Build: The Intent Brief; UX Audit Order and Severity; Crowded Toolbar: Six Fixes; Design Rationale Comments; Permission Requests; Tree View; Keyboard Shortcuts; Pull to Refresh; CSS Before JavaScript; Share Dialog.

In `references/interaction.md`: Accordion Disclosure; Behind the Button; Bottom Sheets; Bulk Actions; Color Picker UX; Command Palette; Context Menu; Data Table; Destructive Actions; Disabled Buttons; Drag and Drop; Dropdown Design; Filter Chips; Hover Trap; Inline Editing; Live Cursors; Modal Hierarchy; Peak-End Rule; Search Experience System; Star Rating; Swipe Actions; Tooltip Design.

## Chat UI System

A chat thread reads as considered or as generated based on six small decisions, not one big one. **Grouping**: consecutive messages from the same sender share one avatar/name, with tight spacing inside the group (~4px) and a visibly looser gap between different senders (~16px), so the eye reads "who's talking" without re-parsing every line. **Timestamps**: a relative date divider by default ("Today", "2 min"), with the precise timestamp only on hover, not printed on every single bubble. **Optimistic send**: the bubble you just sent renders instantly, before the server confirms it, so sending never feels like it's waiting on the network. **Scroll anchoring**: a new incoming message never yanks someone who's scrolled up back to the bottom; show a "new messages" pill instead, and only auto-scroll if they were already at the bottom when it arrived. **Typing indicator**: lives inline in the message flow itself, in the sender's own row, not as a separate fixed status line disconnected from where the message will actually appear. **Composer**: the input grows with content up to a cap (around 5 lines), then switches to its own internal scroll rather than pushing the whole thread up indefinitely.

**The composer under load.** Anchored at the bottom, the composer grows upward as lines are added, and its toolbar (attach, options, send) stays fixed in place, so the send button never moves under a thumb. Files dropped or pasted onto the composer upload inline as chips inside the input, each with its own progress and a remove control, never in a separate modal. While a response is generating, send becomes stop in exactly the same spot, and turns back into send when the response ends or is stopped.

**Honest indicators.** Show a typing or working indicator only while work is really happening. No padded delay to seem thoughtful, no indicator that starts and stops over and over with nothing sent, and remove it promptly when nothing is coming.

Do:
- Group consecutive same-sender messages under one avatar
- "New messages" pill instead of yanking scroll position
- Composer grows to a capped height, then scrolls internally
- Composer grows upward with a fixed toolbar; attachments upload as chips inside it
- Send swaps to stop in the same spot while a response generates

Avoid:
- A typing indicator floating outside the message flow it refers to
- A timestamp printed on every bubble instead of on hover
- An artificial typing delay, or an indicator that keeps restarting with nothing sent

Note: **Back end not included.** These six decisions cover front-end behaviour only. Presence, typing indicators and read receipts also need real back-end work (a live connection and presence tracking), and how typing and read receipts behave with several people in one thread is a separate decision.

Code (CSS):

```css
/* tell 01, grouping: tight within a sender, loose between senders */
.msg + .msg[data-same-sender] { margin-top: 4px; }
.msg + .msg:not([data-same-sender]) { margin-top: 16px; }

/* tell 04, scroll anchoring: pill instead of yanking scroll position */
if (isScrolledToBottom(list)) list.scrollTop = list.scrollHeight; // only if already at bottom
else showNewMessagesPill(); // otherwise let them stay where they are

/* tell 06, composer: grows to a cap, then scrolls internally */
.composer { max-height: calc(5 * 1.4em); overflow-y: auto; field-sizing: content; }
```

## Interactive State & Affordance

Every interactive element earns its keep by answering two questions instantly: did my click register, and was this ever clickable in the first place. Feedback within 100 milliseconds is the real deadline; past it, someone starts wondering whether the click landed at all, so a control either changes state immediately or shows a loading indicator the moment it's pressed, never neither. Affordance has to be just as unambiguous: if someone has to wonder whether something is clickable, the design already failed, so clickable things look clickable and decorative things don't. One control needs all six states actually designed, not improvised. Default sits at rest. Hover adds a cursor change plus a visual lift. Focus gets a distinct 2px ring offset 2px from the element, visible against both light and dark backgrounds, never a removed outline with nothing put in its place. Active shows a brief scale down or colour darken on press. Disabled takes a muted look derived from the project tokens (a reduced-opacity or mixed colour token, never a one-off value) with a not-allowed cursor. Loading swaps in an inline spinner and switches the label to its verb form, such as “Saving…”. A button reads as a button through fill or border and padding, never colour alone, and its label names the action rather than saying “Click here”. A link stays underlined or holds a clearly distinct colour with a pointer cursor on hover; never style plain, non-clickable text the same way, and never make a whole row clickable while also nesting a real button inside it, since the two targets fight each other for the same click. The same states need to reach a screen reader, not just a sighted eye: `aria-pressed` for a toggle's own state, `aria-busy` while something loads, `aria-disabled` always paired with the visual treatment rather than standing in for it, `aria-live="polite"` on a status message that updates without a reload, and the real semantic element for the job: a button is an actual `<button>`, a link is an actual `<a>`.

**Hover in the project’s own language.** A hover changes one visible property, and uses the separation language the project already chose: a colour shift in a flat design, a border change in a bordered one, a raised elevation in one built on shadows. On long-form content (articles, docs and help pages), visited links look different from unvisited ones, so readers can see where they have already been.

**Ripple, optional.** A press can also be confirmed by a ripple that starts at the pointer position and spreads across the control in about 300 to 400ms. It is optional, it belongs to the active state rather than adding a second hover effect, and it stays clipped inside the control’s own shape.

Do:
- All six states (default, hover, focus, active, disabled, loading) actually designed, not improvised
- Focus ring visible on both light and dark backgrounds, never a removed outline with nothing replacing it
- `aria-pressed`/`aria-busy`/`aria-disabled` paired with the matching visual treatment
- Hover changes one visible property, in the project’s own colour, border or elevation language
- Visited links styled differently on long-form content

Avoid:
- Plain non-clickable text styled like a link, or a clickable row with a real button nested inside it
- A hover that changes colour, border, shadow and size all at once

Code (CSS + JS):

```css
/* all six states, none improvised */
.btn { padding: 8px 16px; border-radius: 6px; cursor: pointer; }
.btn:hover { box-shadow: 0 2px 4px rgb(0 0 0 / .08); }
.btn:focus-visible { outline: 2px solid var(--accent); outline-offset: 2px; } /* never outline: none alone */
.btn:active { transform: scale(.97); }
.btn:disabled { opacity: .5; cursor: not-allowed; }
.btn[aria-busy="true"] { pointer-events: none; }

function setLoading(btn, isLoading) {
  btn.setAttribute('aria-busy', String(isLoading));
  btn.disabled = isLoading; // prevents double-submit, not just visual
  btn.textContent = isLoading ? 'Saving…' : 'Save changes';
}
```

## Click Target Sizing

Touch and accessibility both want generous room to land a tap, and the numbers are specific rather than a vague instruction to “make it bigger”. A button clears 44 by 44 pixels end to end, the iOS and WCAG AAA floor, even when the visual icon sitting inside it is smaller; the touch zone is what counts, not the glyph. A form field's tap target holds at least 48 pixels of height. Two adjacent buttons keep at least 8 pixels of gap between their edges, tight enough to read as a group, wide enough that a thumb doesn't land on the wrong one. A text link inside a paragraph can size naturally with the surrounding copy, but stays visually isolated from any other link sitting right next to it. Anywhere a control's visual size falls under 44 by 44, pad the invisible touch zone out to that floor instead of shrinking the rule to fit the design.

**The minimums by platform.** 44 by 44 points on iOS, 48 by 48dp on Android, and on the web at least 24 by 24 CSS pixels at WCAG 2.2 level AA, which is a floor and not a goal. Grow the hit area with padding, not by enlarging the icon: a 20px icon with 12px on every side makes 44. Hit areas never overlap, so when two small buttons sit close together, the invisible areas are trimmed to meet with space between them.

Do:
- 44×44px minimum touch zone on every button and icon button, icon size aside
- 48px minimum height on a form field's tap target
- Padding that brings a 20px icon up to 44px
- Hit areas that never overlap

Avoid:
- Two adjacent buttons with less than 8px between their edges
- Treating the 24px legal minimum as the target size

Variant: **Variant B: a 44 by 44px minimum touch zone (48px height for a form field).** Use when: the surface is touch-first, client-facing, or has to meet the iOS and WCAG AAA floor. The same 44px is repeated in Hover Trap. Variant A: tap targets of at least 36 to 40px. Use when: you are matching an existing dense product whose compact rows already ship 36px row actions. Both are kept on purpose.

Code (CSS):

```css
.icon-btn {
  width: 44px; height: 44px; /* touch zone, independent of the icon's own size */
  display: flex; align-items: center; justify-content: center;
}
.icon-btn svg { width: 18px; height: 18px; } /* the icon can stay small; the target can't */

.field input, .field select { min-height: 48px; }
.btn-row { display: flex; gap: 8px; } /* 8px floor between adjacent targets */
```

## Action Priority

A screen earns clarity by admitting it only has one truly primary action, rarely two, and letting everything else sit visibly lower. Primary gets the solid, filled treatment in the brand or accent colour at the largest size on the screen, usually top right or leading the main column, and there is only one of it. Secondary covers two to three actions at most, outlined or ghost styled, neutral in colour, sized the same as the primary or a touch smaller. Tertiary is everything else: unlimited in count, living as a text link, an icon button, or folded into an overflow menu instead of competing on the main surface. A screen with more than two solid, equally weighted buttons hasn't been prioritised, it's just been listed. A destructive action never wears the primary style, no matter how important deleting something feels in the moment.

Do:
- One true primary action per screen, at most two
- Secondary actions capped at 2-3, visibly quieter than primary

Avoid:
- Three or more solid, equally weighted buttons competing for the same click
- A destructive action styled as the primary button

Code (CSS):

```css
.action-primary   { background: var(--accent); color: #fff; } /* 1 per screen, rarely 2 */
.action-secondary { background: transparent; border: 1px solid var(--border); } /* 2-3 max */
.action-tertiary  { background: none; border: none; color: var(--text-muted); text-decoration: underline; } /* unlimited, or fold into overflow */

/* refuse at review time: more than one .action-primary in the same view,
   or a destructive control wearing .action-primary */
```

## Time-Block Dragging

A drag that creates or resizes something with a real value attached, a scheduled time block, a price range, a crop area, owes that value back to the user while the drag is still happening, not just a shape sliding around with the result revealed only on release. A small heads-up readout tracking the pointer, showing exactly what start, end, and duration the drop would produce, turns a guess into a controlled action. Snapping to a fixed interval (15 minutes, not a free pixel) removes the fiddly precision nobody actually wants, since no one is trying to end a meeting at 10:47. And once a block exists, only the edge that should move stays draggable: resizing from the bottom handle changes duration while the start time locks in place, so a resize can never accidentally turn into an unintended reschedule.

Do:
- Live start/end/duration HUD tracking the pointer, updated on every pointermove
- Snap to a fixed interval (15 min), not free-pixel positioning
- Lock the start edge once a block exists, resize only from the bottom handle

Avoid:
- Silent dragging with no numeric feedback until release
- Letting either edge move during a resize, ambiguous whether the event moved or changed duration

Note: In a calendar the same mechanics hold (snap to 15 minutes, resize from the bottom edge only, the time label updates while you drag, not after), plus two more: drag on empty space to draw a new event, and move an existing event by its body. See Calendar Week View (entry 28) for the layout rules around it.

Code (JS: the exact code driving the demo):

```js
var SNAP = 15, MIN_DUR = 15; // 1px == 1 minute in this demo's column
handle.addEventListener('pointerdown', function(e){
  startH = event.offsetHeight;
  startY = e.clientY;
  handle.setPointerCapture(e.pointerId); // same handle-capture approach as the resizable-panel pattern
});
handle.addEventListener('pointermove', function(e){
  var raw = startH + (e.clientY - startY);
  var snapped = Math.round(raw / SNAP) * SNAP; // snap to the grid, not the pixel
  if (snapped < MIN_DUR) snapped = MIN_DUR;
  event.style.height = snapped + 'px'; // top never changes: start stays locked, only duration moves
  hud.textContent = fmt(startMin) + ' to ' + fmt(startMin + snapped) + ' · ' + snapped + 'm';
});
```

## Calendar Week View

A busy week stays readable because of six layout rules, not because of extra chrome. **1. Grid and now.** Seven columns and 24 rows, one hour each; hour labels sit on the grid line, not inside the cell; a red line marks the current time; and the view opens scrolled to now, not to midnight. **2. Colour per calendar.** Show calendar colour as a 3px stripe on the left edge of each event with the fill at about 10%, so the title stays readable on every colour; full fills turn a busy week into a rainbow. **3. Overlaps.** Two events in the same hour sit side by side at half width each, three at a third each; never stacked, and never hidden behind a “+1 more”. **4. Height is duration.** 60px per hour; a 15 minute event still gets a one-line clipped title, and anything shorter is a bar you can hover for the title. **5. Drag on empty space.** Drag on empty space to draw an event, snap to 15 minutes, move it by its body, resize from the bottom edge only, and update the time label while dragging, not after (the mechanics are in Time-Block Dragging, entry 27). **6. All-day row.** All-day events live in a pinned row above the grid that stays put while the hours scroll, so they never eat the morning.

Do:
- Hour labels on the grid line, a red now line, and the view opened scrolled to now
- Calendar colour as a 3px left stripe with a fill of about 10%, not a full fill
- Same-hour events side by side (half width, a third), with a cap of about four and a “+N” fallback beyond it
- Height proportional to duration: 15 minutes keeps a one-line clipped title, shorter becomes a hover-for-title bar
- All-day events in a pinned row above the scrolling hours

Avoid:
- Full-colour fills that turn a busy week into a rainbow
- Stacking overlapping events on top of each other
- Opening the view at midnight

Note: **Craft choices, and one opinion.** Most of this is standard calendar convention (a now line, colour-coded calendars, side-by-side overlaps, height proportional to duration, a pinned all-day strip, 15 minute snapping). The exact numbers (60px per hour, the 3px stripe, the 10% fill) are example choices, not standards, and the “never a plus one” overlap rule is an opinion: with four or five overlapping events the side-by-side columns become too narrow to read, which is why the major calendar apps cap the columns and show “+N” beyond that. Use a cap of about four, then fall back to “+N”. One answer for three or more all-day events is to divide the row again and show the detail on hover only, which gets thin as the count grows.

Code (CSS + JS):

```css
/* 7 columns, 24 rows, 60px per hour; hour labels sit on the grid line, not inside the cell */
.cwv-grid  { display: grid; grid-template-columns: 44px repeat(7, 1fr); }
.cwv-day   { position: relative; height: calc(24 * 60px);
             background-image: repeating-linear-gradient(to bottom, var(--border) 0 1px, transparent 1px 60px); }
.cwv-hour  { position: absolute; transform: translateY(-50%); }
.cwv-now   { position: absolute; left: 0; right: 0; height: 2px; background: #c0392b; } /* the red now line */

/* colour per calendar: a 3px stripe plus a fill of about 10%, so the title stays readable on every colour */
.cwv-event { border-left: 3px solid var(--cal); background: color-mix(in srgb, var(--cal) 10%, var(--card)); }

/* all-day events: a pinned row above the scrolling hours */
.cwv-allday { position: sticky; top: 0; z-index: 3; background: var(--card); }

const PX_PER_MIN = 1; // 60px per hour, so height is duration
function place(ev, overlapping) { // overlapping = events sharing the same hour, in start order
  const n = Math.min(overlapping.length, 4); // about four columns is the readable limit, then show "+N"
  const col = overlapping.indexOf(ev) % n;
  ev.el.style.top    = ev.startMin * PX_PER_MIN + 'px';
  ev.el.style.height = (ev.endMin - ev.startMin) * PX_PER_MIN + 'px'; // 15 minutes = 15px: one clipped line; shorter = a hover bar (title attribute)
  ev.el.style.width  = (100 / n) + '%';   // two events: half each; three: a third each; never stacked
  ev.el.style.left   = col * (100 / n) + '%';
}
scroller.scrollTop = nowMinutes * PX_PER_MIN - 120; // open scrolled to now (with a little context above), not midnight
```

## Voice Message Recorder

A hold-to-record voice button makes five decisions, and each one gives the gesture a visible way out. **Press:** the timer starts and the button swells out past the thumb in the same frame as the press, before the first word, so the person can see it is recording; feedback hidden under the thumb leaves them asking whether it heard them. **Cancel:** sliding left past a fixed line turns the hint into a trash can, so releasing before the line sends and releasing past it deletes. **Lock:** for a long message, sliding up locks the recording and frees the thumb; a stop button and a send button replace the gesture, so nothing ends by accident.

**Mic check:** a live input waveform moves with the voice, and a flat line for 2 seconds raises a banner (No sound for 2 seconds. Your mic looks muted.) with an Unmute button, before a whole minute is wasted. **Playback:** the listener’s bubble shows the length as a scrubbable waveform, with a draggable playhead, timestamps as jump points, a 1x to 1.5x speed toggle, and the time shown as time left, counting down.

Do:
- Timer and swell visible past the thumb on press, before any sound
- A fixed cancel line: past it, release deletes
- Slide up to lock long messages, then explicit stop and send
- A flat waveform for 2 seconds raises a muted-mic warning with Unmute

Avoid:
- Recording feedback hidden under the thumb
- A long recording that ends the moment the thumb slips

Code (JS):

```js
// hold to record, slide left to cancel, slide up to lock
const CANCEL_X = -120; // px left of the start point: past it, release deletes
const LOCK_Y = -80;    // px above the start point: past it, recording locks
mic.addEventListener('pointerdown', e => {
  start = { x: e.clientX, y: e.clientY }; recorder.start();
  ui.showTimerAndSwell(); // same frame as the press, before any sound
});
mic.addEventListener('pointermove', e => {
  ui.setCancelHint(e.clientX - start.x < CANCEL_X ? 'trash' : 'slide');
  if (e.clientY - start.y < LOCK_Y) { locked = true; ui.showStopAndSend(); }
});
mic.addEventListener('pointerup', e => {
  if (locked) return; // only the stop or send button ends a locked recording
  (e.clientX - start.x < CANCEL_X) ? recorder.discard() : recorder.send();
});
// mic check: flat input for 2 seconds means a muted mic
if (msSinceLevelAbove(0.02) > 2000) ui.banner('No sound for 2 seconds. Your mic looks muted.', 'Unmute');
```

## Primary Button Anatomy

Six decisions make a primary button read as the main action, and none of them is the colour. **Size:** 48px tall (never under 44px; a 40px button is a target the thumb misses) with 24px of side padding. **Label:** 17px, weight 600, sentence case with no shouting capitals, and a verb plus an object that says exactly what the tap will do: Add to cart, never OK, Submit or Click here. **Contrast:** the label at 4.5:1 or better and the button’s edge at 3:1 or better against the page (7:1 is the AAA text level); a flat grey fill at 1.6:1 has no edge and disappears, so a 1px rim at about 4:1 and a white label at about 14:1 fix it.

**Depth:** light comes from above, so a lit top edge (1px of white at 16%) and a shadow that falls down (y 8, blur 24); a recessed 6px track and a rim light in the one accent are optional extras (see the caveat). **Detail:** one icon only, 20px, sitting 10px from the label, and for a pill the radius is height / 2 (24 on a 48px button). **Motion:** hover answers in 200ms, a press sinks the button 1px in 120ms, and a slow action shows a spinner that becomes a check (Added), easing out over about 200ms: feedback in 100ms, done in 300.

Do:
- 48px tall, 24px side padding
- A verb plus an object, 17px semibold, sentence case
- Label at 4.5:1, edge at 3:1 against the page
- A spinner that becomes a check on a slow action

Avoid:
- OK, Submit or Click here as the label
- A flat grey fill with no visible edge
- Two icons on one button

Note: **The finish draws real pushback.** A glossy treatment (recessed track, rim light) is often read as dated, or as the way machine-generated buttons look. Treat size, label, contrast and motion as the rules and the depth finish as an optional style, checked against AI Slop: What Not To Do before use. Keyboard focus needs its own visible state too (Focus States, Navigation entry 01).

Variant: **Corner shape, two variants.** Variant A: a pill, radius = height / 2. Use when: the product’s shapes and type are round and friendly and the button stands on its own. Variant B: a small-radius rectangle from the system radius scale. Use when: the product is dense or technical, or the button sits beside inputs and cards that share that small radius. Both kept on purpose.

Variant: **Visible size versus hit area, two variants.** Variant A: the visible button is 48px tall. Use when: it is the primary action on a touch screen. Variant B: the visible button may be smaller as long as its hit area and clearance reach 44px (consistent with Click Target Sizing, Interaction entry 25). Use when: secondary or dense controls.

Code (CSS):

```css
.btn-primary {
  min-height: 48px; padding: 0 24px;      /* never under 44px tall */
  border-radius: 24px;                /* height / 2 for a pill; variant B: var(--radius-sm) */
  font-size: 17px; font-weight: 600;  /* sentence case, verb + object */
  display: inline-flex; align-items: center; gap: 10px; /* one 20px icon, 10px from the label */
  box-shadow: inset 0 1px 0 rgb(255 255 255 / .16), /* lit top edge */
              0 0 0 1px var(--btn-edge),            /* edge at 3:1 or better against the page */
              0 8px 24px rgb(0 0 0 / .22);          /* shadow falls down */
  transition: box-shadow 200ms ease-out, transform 120ms ease-out;
}
.btn-primary:active { transform: translateY(1px); }  /* press sinks 1px */
.btn-primary:focus-visible { outline: 2px solid var(--focus); outline-offset: 2px; }
```

## Before You Build: The Intent Brief

A screen built straight from the data model comes out shaped like the database: every field, every filter and every action at the same volume. Five answers, written down before any markup, shape it around the person instead. **Who** uses it (role, expertise, how often). **Primary action:** the one thing they do here 80% of the time. **Secondary actions:** the next two or three, the 15% case. **Context:** where and how it is used (a phone between jobs, a focused desk session, a shared screen, an incident at 2am). **Worst case:** the worst thing that can happen here (data loss, the wrong recipient, an irreversible action, a missed deadline). Ask for any missing answers in one message, never drip-fed, and keep the five as a short brief at the top of the work; every later decision should trace back to it.

**Turning answers into layout.** A primary action used 80% of the time gets one prominent button, never a menu item. An irreversible worst case gets a confirmation step plus undo, never a single click. A wrong-data worst case keeps the identifying context (name, ID, timestamp) on screen at all times. A phone check-in gets one column, no sideways scroll and actions within thumb reach. Focused desk work can carry several panes, visible keyboard shortcuts and higher density. An incident at 2am gets high contrast, big targets and no clever interactions. A frequent expert gets density and batch actions without hand-holding tooltips; an occasional novice gets space, progressive disclosure and inline help.

**Shapes the brief rules out.** A table of every field when the primary action needs three. A destructive action sitting next to the primary one. Every available filter shown by default. A modal for the screen’s primary action, where inline editing or a dedicated page belongs (Modal Hierarchy, entry 17). Tabs for sections that are not mutually exclusive. Mockups and demos use realistic placeholder content (a plausible name, a real-looking invoice number), never Lorem Ipsum and never a real customer’s details. When the owner says just build it, write the brief from stated assumptions, mark it as assumed, and keep moving; if the owner overrides a rule after a one-line warning, build it their way.

**When to ask and when to build.** Read the request and the project first; most answers are already there. Ask only when all three hold: the request is open, two or more of who, the primary action and the worst case are still unknown, and someone is actually there to answer. Otherwise write down your assumptions, mark them as assumed, and build.

**Unknown data, honestly marked.** When the shape of an API is unknown, write the type you are assuming and say plainly that it is assumed. Never add mock routes or hardcoded sample rows to make a real screen look alive; a screen that looks finished but runs on fake data hides the work still to do.

**A dashboard brief.** For a dashboard, the primary action becomes the two or three questions the person arrives with at the moment they open it: am I on track this month, what needs me today, what changed since yesterday. Give each panel exactly one of those questions to answer, place the panels in the order the questions get asked, and cut any panel that answers a question nobody brings.

Do:
- Five answers (who, primary, secondary, context, worst case) written down before any markup
- The worst case sets the friction: irreversible means a confirmation plus undo
- Realistic placeholder content in every mockup
- The request and project read first; questions only when the request is open, two of who, primary action and worst case are unknown, and someone can answer
- An assumed API type written down and labelled as assumed
- On a dashboard, each panel answers one of the two or three questions the person opens it with, in that order

Avoid:
- A table of every database field because the data model has them
- A modal or a menu item for the action people take 80% of the time
- Lorem Ipsum, or a real customer’s details, in a demo
- Mock routes or hardcoded sample rows wired into a real screen

Code (TEXT):

```
INTENT BRIEF (assumed until confirmed)
User:          support agent, daily, non-technical
Primary:       look up one customer during a live call
Secondary:     reset password, view recent activity
Context:       desktop, sometimes a phone, always in a hurry
Worst case:    acting on the wrong customer
Implications:  search owns the top of the page
               name, email and ID stay visible once a customer is open
               suspend and delete sit behind a typed confirmation
```

## UX Audit Order and Severity

An audit is useful when every line names one element and one concrete fix. Start by writing down the screen’s inferred intent (primary user, primary action, worst case); if the intent is unclear, ask before critiquing, because critique without intent comes out wrong. Then rank every finding on four levels. **P0** breaks the primary flow or risks data loss or a wrong action (a destructive button with no confirmation, the primary action below the fold). **P1** degrades usability for most people (unclear tab labels, a twelve-column table, no empty state). **P2** is friction people will hit but get past (missing autocomplete hints, missing hover states). **P3** is polish (a toast that leaves too soon, an inconsistent focus ring). Five to twelve findings is the healthy range: more than twelve is a list of nitpicks, and fewer than five is being too kind.

**Walk the lenses in this order.** Intent and hierarchy: the primary action is obvious in three seconds, there is one primary, destructive actions are not styled as primary, and values trace back to the project’s tokens. Information architecture: grouped by the person’s mental model, one scanning pattern, tables cut to five to seven columns. States: loading, empty, partial, error, success and offline (Six Data States, Feedback entry 13). Affordance and feedback: clickable looks clickable, every state is designed, the focus ring is visible, targets are 44px, feedback lands inside 100ms, and friction matches the risk. Forms: seven visible fields at most, labels above, smart defaults, validation on blur, specific errors. Copy: verbs on buttons, tooltips that clarify, no Something went wrong, empty states that teach, you rather than the user. Accessibility: never colour alone, AA contrast on text, labelled icon buttons, focus order matching visual order, the whole flow usable by keyboard. Mobile: one column, no sideways scroll, a sticky primary action on long forms, modals the keyboard cannot cover. Perceived speed: skeletons that match the layout, optimistic updates where safe, progress on long work.

**Report shape.** A table sorted P0 first with five columns: number, severity, issue, why it matters to a real person, and the fix. Then the three fixes worth the most, written out in full with code. Then what is working, so a good decision survives the rewrite. A review of a diff before merge uses the same scale grouped as must fix (P0 and P1), should fix (P2) and nice to fix (P3), each pointing at a file and line. A restyle pass is visual only: tokens, type, spacing, finish and interactive states change, while logic, structure and the meaning of the copy stay put, and any structural problem spotted on the way gets one flag line for the audit instead of a silent fix. If the owner disagrees with a finding, record the call once and move on.

**Run a mechanical pass over the code before writing findings.** Search the code for each of these, because each one is a fact rather than an opinion: an outline removed with no focus style put in its place, an input with no label, an icon-only button with no accessible name, a click handler on something that is not a button or a link, a click target nested inside another click target, colour as the only way a meaning is shown, text contrast below AA (computed, not judged by eye), touch targets under 44px, a failure the person cannot recover from, a destructive call with no confirmation or undo, and the tells of overflow on a phone (fixed widths, rows that never wrap, 100vw, a wide table with no scroll region of its own). Every hit is its own finding in the table, never folded into one general line.

**Severity has a floor.** A failure against WCAG level A or AA is at least P1, and so is any failure the person cannot recover from. A removed focus ring is P1, because a keyboard user is lost on the page; a focus ring that is only inconsistent is P3.

**Match the output to the word used.** When someone asks for an audit or a review, give the full report. When they ask to fix or improve a screen, give the fixed code, with only two things above it: the inferred intent, and the three to five P0 or P1 findings the fix deals with.

Do:
- Inferred intent written first, with every finding tied to it
- Every row names a specific element and an actionable fix
- Five to twelve findings sorted P0 first, then the top three in full, then what is working
- A mechanical code pass first, with every hit logged as its own finding
- WCAG A or AA failures, and failures with no recovery, ranked P1 or higher
- Fix or improve answered with fixed code, below the intent and the three to five P0 or P1 findings

Avoid:
- Vague advice such as “consider improving the hierarchy”
- More than twelve findings, or an audit with no what is working section
- A restyle that quietly changes logic or structure
- Padding the table with nitpicks to reach a target count
- A removed focus ring ranked as polish

Variant: **How many findings, two variants.** Variant A: five to twelve findings, where more than twelve is a list of nitpicks and fewer than five is being too kind (the rule above). Use when: auditing a whole screen or flow that has never been reviewed. Variant B: no minimum count. A two-row table, or one line saying there is no P0 or P1, is a valid audit, and real findings past twelve go in a one-line Also found list under the table. Use when: the screen is small, has been reviewed before, or genuinely has few problems. Never invent findings to reach a number.

Code (TEXT):

```
## Inferred intent
Primary user: ...   Primary action: ...   Worst case: ...

| # | Sev | Issue (named element)            | Why it matters        | Fix                               |
|---|-----|----------------------------------|-----------------------|-----------------------------------|
| 1 | P0  | Row Delete styled like Edit      | one misclick deletes  | move to overflow, typed confirm   |
| 2 | P1  | 12 columns, 3 decision-relevant  | overload on every row | cut to 5, rest in a detail view   |

## Top 3 fixes (in full, with code)
## What is working
```

## Crowded Toolbar: Six Fixes

Find the crop tool. That pause has a name: Hick’s heuristic (Psychology, entry 02). The more equal choices you show, the longer people take to pick one, and decision time grows with every doubling of options, so twelve icons feel slow before anyone taps. Stop showing every tool. Six fixes for a crowded toolbar:

**1. Keep the 3 to 5 tools people use every day.** Count what they tap, not what you shipped. **2. Give one action the accent.** The rest stay quiet so the eye lands on the first try. **3. Put a word under every icon.** A label turns a guess into a glance. **4. Move rare tools behind More.** Rotate, flip and stickers stay one tap away, never in the way. **5. Group what is left by job.** Edit, then adjust: two short groups read faster than one long row. **6. One exception, experts.** Give them shortcuts so they skip the menu entirely.

Where it meets the rest of this library: one accent is Action Priority (entry 26), and the labels under icons are the same call as labelled icon buttons in the UX Audit accessibility lens (entry 32).

Do:
- Three to five everyday tools visible, chosen from usage counts
- One accented action, a word under every icon
- Rare tools behind More, the rest grouped by job, shortcuts for experts

Avoid:
- A long row of equal, unlabelled icons for every feature that shipped

Code (HTML):

```html
<div role="toolbar" aria-label="Edit photo">
  <div role="group" aria-label="Edit">
    <button class="tool is-accent" aria-keyshortcuts="C"><svg aria-hidden="true"/>Crop</button>
    <button class="tool"><svg aria-hidden="true"/>Adjust</button>
  </div>
  <div role="group" aria-label="Add">
    <button class="tool"><svg aria-hidden="true"/>Text</button>
    <button class="tool" aria-haspopup="menu">More</button> <!-- rotate, flip, stickers -->
  </div>
</div>
```

## Design Rationale Comments

A code comment earns its place when it explains a reason a future reader cannot see in the code itself: why the Delete button sits in the overflow menu, why a table hides two columns under 1024px, why a toast stays for 6 seconds and not 3. The code already says what it does; the comment says why it has to be that way, so the next person does not undo a decision they could not see.

A comment never points at the brief, the ticket thread or the conversation that produced it (as requested, per the brief, as discussed). The next reader has none of that, and the pointer means nothing once the conversation is forgotten. Write the reason itself, in one line, next to the code it explains.

Do:
- A one-line reason the code cannot show on its own
- The comment placed next to the code it explains

Avoid:
- Comments such as as requested, per the brief or as discussed
- A comment that only repeats what the code already says

Code (JSX):

```jsx
// Avoid: points at a conversation the next reader never saw
// moved Delete into the menu, as requested in the brief

// Do: the reason itself
// Delete lives in the overflow menu: a visible button on every row gets hit by mistake
<RowMenu items={[{ label: 'Delete invoice', onSelect: confirmDelete }]} />
```

## Permission Requests

Never ask for device permissions at first launch. A wall of camera, location, contacts and notification prompts before the person has done anything gets refused out of reflex, and the system dialog is often one shot: once refused, the app cannot show it again and the only way back is the device Settings. Ask for one permission at a time, right after the person chooses the feature that needs it: the camera when they tap Scan receipt, location when they tap Find nearby, notifications after they book something worth a reminder.

**Explain first, in the app.** Before the system dialog, show a short in-app card that says what the person gets, in their terms: “Scan receipts straight into your expenses”, not “This app needs camera access”. The card has two buttons, Continue (which opens the system dialog) and Not now. A Not now on the in-app card costs nothing, because the card can be shown again the next time they reach for the feature; a refusal in the system dialog may be permanent.

**Denied is a state, not a dead end.** When permission is refused, keep the feature visible where it was. Say in one line why it is not working and link straight to the app’s page in system Settings (Turn on camera in Settings). Never hide the feature, and never let it fail silently with a blank camera view or an empty map.

Do:
- One permission at a time, asked right after the person picks the feature that needs it
- An in-app card naming the concrete benefit before the system dialog
- A refused feature stays visible, with one line of reason and a direct Settings link

Avoid:
- A run of permission prompts at first launch
- Generic copy such as “This app needs access to your camera”
- Hiding a feature, or letting it fail silently, after a refusal

Code (JS):

```js
async function startScan() {
  const state = await permissions.query({ name: 'camera' });
  if (state === 'granted') return openScanner();
  if (state === 'denied') return showDenied('Turn on camera in Settings to scan receipts');
  // not asked yet: explain in the app first, the system dialog may be one shot
  const ok = await showPrePermissionCard({
    title: 'Scan receipts straight into your expenses',
    confirm: 'Continue', cancel: 'Not now'
  });
  if (!ok) return; // Not now: free to ask again next time
  if (await requestSystemCamera()) openScanner();
  else showDenied('Turn on camera in Settings to scan receipts');
}
```

## Tree View

A file tree is read by its indentation, so the indent has to be exact. Indent every level by the same fixed step (16px is a good default) and never by the width of an icon or a label, and draw a thin vertical guide line down from each open folder to its last child, so in a deep tree the eye can follow which folder a row belongs to without counting steps.

**Show expansion with the chevron alone.** The chevron to the left of the folder rotates 90 degrees when the folder opens (about 150ms), and the folder icon itself stays the same. Swapping a closed folder icon for an open one as well gives the eye two signals that change at once and a row that jumps width.

**A full keyboard model.** The tree is one tab stop. Up and Down move between visible rows. Right opens a closed folder, and on an open folder moves to its first child. Left closes an open folder, and on a closed folder or a file moves to its parent. Home and End jump to the first and last visible row, Enter opens the selected item, and typing a letter jumps to the next row starting with it. Use the tree roles (`role="tree"`, `treeitem`, `aria-expanded`) so a screen reader announces the level and state. Dragging onto a closed folder opens it after a short hover (Drag and Drop).

Do:
- A fixed indent per level, with a guide line from each open folder
- The chevron rotates; the folder icon stays the same
- Arrow keys: Right opens, Left closes, Up and Down move between rows

Avoid:
- Indentation that drifts with icon or label widths
- Swapping the folder icon and rotating the chevron at the same time
- A tree that only works with a mouse

Code (CSS):

```css
.tree-row { padding-left: calc(var(--level) * 16px); }
.tree-group { position: relative; }
.tree-group::before {           /* guide line from the open folder */
  content: ''; position: absolute; top: 0; bottom: 0;
  left: calc(var(--level) * 16px + 7px);
  border-left: 1px solid var(--border);
}
.tree-chevron { transition: transform 150ms ease-out; }
[aria-expanded="true"] > .tree-chevron { transform: rotate(90deg); }
```

## Keyboard Shortcuts

A shortcut nobody sees never gets learned. Show each action’s shortcut right-aligned on its menu row, in a muted key cap, so every trip through a menu teaches it, and repeat the same shortcut in the action’s tooltip (Tooltip Design). The command palette lists them the same way (Command Palette).

**Teach at the right moment, once.** After someone has done the same action by mouse several times (three is a fair default), show one short, dismissible tip with its shortcut: “Tip: Cmd+D duplicates the selected row”. Never on the first use, when they are still finding the feature, and never the same tip twice; a tip that keeps returning becomes noise people close without reading.

**One action, one binding.** Give each action exactly one shortcut and keep it the same on every screen: if Cmd+D duplicates a row in one list, it duplicates in every list, and it never means delete somewhere else. Show the platform’s own modifier (Cmd on a Mac, Ctrl on Windows), and do not take over shortcuts the browser or system already owns.

**Single-key shortcuts stay off while someone types.** A shortcut with no modifier (E to archive, R to rename) must not fire while focus is in a text field, a text area or anything editable, or typing a word runs commands. Check the focused element before handling the key, and keep shortcuts with Cmd or Ctrl for actions that must work everywhere.

Do:
- Shortcuts right-aligned on every menu row, and repeated in tooltips
- One short tip after about three mouse uses of the same action, shown once
- One binding per action, the same everywhere in the product
- Ignore single-key shortcuts while focus is in a field

Avoid:
- A shortcut tip on the first use, or the same tip shown again
- One key combination doing different things on different screens
- Overriding browser or system shortcuts

Code (JS):

```js
// count mouse uses; teach the shortcut once, on the third
function trackMouseUse(action) {
  const key = 'uses:' + action.id;
  const uses = Number(store.get(key) || 0) + 1;
  store.set(key, uses);
  if (uses === 3 && !store.get('tipShown:' + action.id)) {
    showTip('Tip: ' + action.shortcut + ' ' + action.verb);
    store.set('tipShown:' + action.id, true);
  }
}
```

## Pull to Refresh

A pull only refreshes once it passes a clear threshold, about 64 to 80px of content movement. Release before that and the list snaps back with no reload, so a slightly too long scroll to the top never triggers a network call by accident.

**Resistance, not a wall.** While pulling, the content moves less than the finger (about half the distance, tapering further the longer the pull), so the pull feels like stretching something rather than dragging the page. On release it settles back with a slight overshoot and an ease-out, never a hard stop.

**Signal the threshold before release.** The stretch indicator fills as the pull grows, and at the threshold it becomes the loading spinner, with one short haptic tick, so the person knows letting go now will refresh. One tick only: no buzz on every pixel of the pull.

**Refresh without blocking.** The list stays scrollable and tappable while the refresh runs. New items are inserted in place at the top, and if the person has scrolled down in the meantime their position is held (a “3 new” pill can take them up), never a jump that throws away where they were reading.

Do:
- A threshold of about 64 to 80px; an earlier release snaps back with no reload
- Content moving about half the finger distance, settling with a slight overshoot
- The indicator turns into the spinner at the threshold, with one haptic tick
- New items inserted in place while the list stays usable

Avoid:
- A refresh that fires on any small pull
- Blocking the list with an overlay until the refresh finishes
- Jumping the reader’s position when new items arrive

Code (JS):

```js
const THRESHOLD = 72; // px of content movement
let armed = false;
function onPull(fingerDy) {
  const dy = THRESHOLD * 1.6 * (1 - Math.exp(-fingerDy / (THRESHOLD * 3))); // rubber band
  list.style.transform = `translateY(${dy}px)`;
  indicator.style.setProperty('--fill', Math.min(dy / THRESHOLD, 1));
  if (dy >= THRESHOLD && !armed) { armed = true; indicator.classList.add('spinning'); navigator.vibrate?.(10); }
  if (dy < THRESHOLD && armed) { armed = false; indicator.classList.remove('spinning'); }
}
function onRelease() {
  settleBack(); // ease-out with a slight overshoot
  if (armed) refresh().then(items => insertAtTop(items, { keepScrollPosition: true }));
}
```

## CSS Before JavaScript

Several interactions that used to need a script are now one line of CSS, and the CSS version is faster, works before the script loads, and keeps the browser’s own accessibility behaviour. Reach for these four first.

**Smooth scrolling.** `scroll-behavior: smooth` on the scrolling element makes anchor links and focus jumps glide without a scroll library. Turn it off under `prefers-reduced-motion: reduce`, where a long animated scroll is exactly what the person asked not to get.

**Truncation.** Cut long text with `text-overflow: ellipsis` for a single line, or `line-clamp` for two or three lines, instead of trimming strings in code. The full text stays in the page, so search, copy and screen readers still get all of it, and the cut point follows the real width at every screen size. Keep the full text reachable: a tooltip, an expand control or the detail page.

**Carousels and paged scrolling.** `scroll-snap-type` on the container and `scroll-snap-align` on each item give a carousel that settles cleanly on each card, with native touch momentum and keyboard scrolling, and no carousel script.

**Native form controls.** `accent-color` themes checkboxes, radios, range sliders and progress bars in the project’s accent, so they match the design without being rebuilt from divs. A rebuilt control has to recreate focus, keyboard and screen reader behaviour by hand, and usually misses some of it.

Do:
- Smooth scrolling in CSS, switched off under reduced motion
- Ellipsis or line clamp for long text, with the full text still reachable
- Scroll snap for carousels and paged lists
- `accent-color` on native checkboxes, radios and sliders

Avoid:
- A scroll library for smooth anchor scrolling
- Cutting strings in code to fit a width
- Rebuilding a checkbox from divs only to change its colour

Code (CSS):

```css
html { scroll-behavior: smooth; }
@media (prefers-reduced-motion: reduce) { html { scroll-behavior: auto; } }

.one-line { overflow: hidden; white-space: nowrap; text-overflow: ellipsis; }
.three-lines { display: -webkit-box; -webkit-box-orient: vertical;
  -webkit-line-clamp: 3; line-clamp: 3; overflow: hidden; }

.carousel { display: flex; overflow-x: auto; scroll-snap-type: x mandatory; }
.carousel > * { flex: 0 0 80%; scroll-snap-align: start; }

:root { accent-color: var(--accent); }
```

## Share Dialog

A share dialog looks like a small form, but it decides who can see something. Treat it as a security screen: one careless switch can make a private document public without anyone noticing.

**Five rules.** **1. Two sections, never one list:** the people who were invited on top, access by link below. **2. A role for every person** (viewer, commenter, editor) in a dropdown on the row, with the owner’s row locked so the last owner can never be removed. **3. Copy link is the main button,** because most sharing is a pasted link, not an email invitation. **4. Pending invites have their own state:** a dashed avatar, a Pending label and a Resend action, never a row that looks like a member. **5. A public link looks different:** when access changes to anyone with the link, the row turns amber and says in words who can open it.

Copying a link must never widen access by itself. Start link access on the most private setting, and say what the copied link does (Only invited people can open this link).

Do:
- Invited people and link access in separate sections
- A role on every row, with the owner row locked
- Copy link as the main button
- Pending invites with a dashed avatar, a label and Resend
- An amber row that says who can open a public link

Avoid:
- Members, invites and link access mixed in one list
- A silent switch from private to public
- Colour as the only sign that a link is public

Code (HTML + CSS):

```html
<section aria-labelledby="people">...</section>
<section aria-labelledby="link">
  <div class="link-access" data-access="public">
    <p role="status">Anyone with the link can open this, including people outside Acme.</p>
  </div>
</section>

.link-access[data-access="public"] { background: var(--warn-tint); border: 1px solid var(--warn); }
.avatar.is-pending { background: none; border: 1px dashed var(--ink-muted); }
```
