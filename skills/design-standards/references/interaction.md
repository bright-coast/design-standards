> A Bright Coast AI skill, made by Rob Lee. github.com/bright-coast/design-standards
> Copyright 2026 Bright Coast AI. For Bright Coast AI clients and people Bright Coast AI has given this link to. You may build what you find here into your own work; you may not republish or resell the material itself. See LICENSE at github.com/bright-coast/design-standards.

# Interaction

The mechanics of clicking, dragging, and typing through a screen, the largest category, and the one most directly reusable across products, from an existing app to a brand-new build.

File 1 of 2: 22 of the 40 Interaction patterns. Use when: buttons, menus, tables, dialogs, drawers, drag and drop, keyboard and touch behaviour.

In this part: Accordion Disclosure; Behind the Button; Bottom Sheets; Bulk Actions; Color Picker UX; Command Palette; Context Menu; Data Table; Destructive Actions; Disabled Buttons; Drag and Drop; Dropdown Design; Filter Chips; Hover Trap; Inline Editing; Live Cursors; Modal Hierarchy; Peak-End Rule; Search Experience System; Star Rating; Swipe Actions; Tooltip Design.

In `references/interaction-2.md`: Chat UI System; Interactive State & Affordance; Click Target Sizing; Action Priority; Time-Block Dragging; Calendar Week View; Voice Message Recorder; Primary Button Anatomy; Before You Build: The Intent Brief; UX Audit Order and Severity; Crowded Toolbar: Six Fixes; Design Rationale Comments; Permission Requests; Tree View; Keyboard Shortcuts; Pull to Refresh; CSS Before JavaScript; Share Dialog.

## Accordion Disclosure

`height: auto` cannot be transitioned in CSS, since the browser just snaps between values. The fix is animating a CSS grid row instead: a single-cell grid whose row goes from `0fr` to `1fr` transitions smoothly regardless of the content’s real height, no JS measurement needed. Sync the chevron rotation to the exact same transition so the two never visibly drift apart, even by a couple of frames.

Do:
- Real `<button>` with `aria-expanded` + `aria-controls`
- Single-open for sequential steps, multi-open for FAQ lists

Avoid:
- Chevron rotation on a different timing curve than the panel

Code (CSS + JS):

```css
/* grid-rows trick: transitions cleanly, no JS height measurement */
.accordion-panel {
  display: grid;
  grid-template-rows: 0fr;
  transition: grid-template-rows 250ms ease;
}
.accordion-panel.open { grid-template-rows: 1fr; }
.accordion-panel > .inner { overflow: hidden; } /* clips during animation */
.chevron { transition: transform 250ms ease; }
.accordion-panel.open ~ .chevron { transform: rotate(180deg); }

button.addEventListener('click', () => {
  const open = button.getAttribute('aria-expanded') === 'true';
  button.setAttribute('aria-expanded', String(!open));
  panel.classList.toggle('open', !open);
});
```

## Behind the Button

Client-side validation exists purely for speed: instant feedback with zero round trips. It is never the safety boundary, because anyone can forge a request and send whatever price or quantity they want. The server has to re-run every check independently, recompute totals from its own source of truth, and wrap the related writes (order, line items, inventory, payment) in a single transaction so a mid-write failure rolls back everything instead of leaving a half-created order. When the response lands, repaint the UI with the server’s real ID and total, not the value you optimistically guessed on the client.

Do:
- Recompute price/total server-side from your own catalog
- One DB transaction for all related writes

Avoid:
- Optimistic UI on a payment or other irreversible action

Code (Node / Express):

```js
app.post('/orders', async (req, res) => {
  // never trust req.body.price, look it up server-side
  const items = await db.getItems(req.body.itemIds);
  const total = items.reduce((sum, i) => sum + i.price * i.qty, 0);

  const order = await db.transaction(async (trx) => {
    const [order] = await trx('orders')
      .insert({ total, status: 'pending' }).returning('*');
    await trx('order_items').insert(
      items.map(i => ({ order_id: order.id, ...i }))
    );
    await trx('inventory').decrement('stock', items);
    return order; // throw anywhere above and the whole transaction rolls back
  });

  res.json({ orderId: order.id, total }); // server truth, not the client's guess
});
```

## Bottom Sheets

Phone screens keep getting taller while thumbs stay the same length, which turns the top of the display into a dead zone for one-handed use. A bottom sheet anchors actions where the thumb naturally rests instead of a top-right corner, and unlike a full modal it keeps the page visible behind it so context is never lost. Snap points let it rest half-open or expand to full height depending on how much content is actually needed, and drag-to-dismiss maps the closing gesture to the same direction the sheet opened from.

**Dismissal, stacking and desktop.** Dismiss on a fast downward flick (faster than about 0.5px per millisecond) or a drag past halfway, whichever comes first; distance alone makes a quick flick bounce back and feel broken. Never stack a sheet on a sheet: replace the content inside the same sheet and add a back arrow at the top left. On desktop the same content becomes a side drawer between 320px and 40% of the screen width, since a bottom sheet stretched across a wide monitor puts content far from the eye.

Do:
- Snap points for half/full height
- Dim + lock body scroll behind the sheet
- Dismiss on a fast flick or a drag past halfway
- On desktop, a side drawer between 320px and 40% of the screen width

Avoid:
- Leaving the background scrollable while it’s open
- A sheet opened on top of another sheet

Code (CSS + JS):

```css
.sheet {
  position: fixed; inset: auto 0 0 0;
  border-radius: 16px 16px 0 0;
  transform: translateY(0);
  transition: transform 250ms ease;
  touch-action: none;
}
.sheet[data-snap="half"] { height: 50vh; }
.sheet[data-snap="full"] { height: 92vh; }
.scrim { position: fixed; inset: 0; background: rgb(0 0 0 / .4); }

let startY = 0, dy = 0;
handle.addEventListener('pointerdown', e => {
  startY = e.clientY;
  handle.setPointerCapture(e.pointerId);
});
handle.addEventListener('pointermove', e => {
  dy = Math.max(0, e.clientY - startY);
  sheet.style.transform = `translateY(${dy}px)`;
});
handle.addEventListener('pointerup', () => {
  if (dy > 120) closeSheet(); else sheet.style.transform = '';
});
```

## Bulk Actions

The header checkbox needs three real states, not two: empty, an indeterminate dash for a partial selection, and fully checked. Clicking while indeterminate should always resolve to select-all, never to clearing. When select-all only grabs the rows visible on screen, the affordance needs to name the true scope (“Select all 247 matching”), and that count has to stay live as filters change. Selection itself belongs in application state keyed by row ID, not in the DOM, so it survives pagination instead of silently resetting on the next page.

**Ranges and counts.** Shift-click selects every row between the last clicked row and this one, and Shift with the arrow keys extends a selection from the keyboard. A bulk destructive button carries the count in its label (Delete 12 invoices), so the scope is read at the moment of the click, and the undo window behind it rests on a reversible soft delete.

Do:
- Selection stored by ID, survives paging
- Undo window instead of a confirm modal on bulk delete
- Shift-click range selection, and Shift plus arrows from the keyboard
- The count in the bulk button label (Delete 12 invoices)

Avoid:
- A vague “select all” that hides the real scope

Code (JS):

```js
let selected = new Set(); // row ids, not DOM refs, survives paging

function syncHeaderCheckbox(totalMatching) {
  headerCheckbox.indeterminate = selected.size > 0 && selected.size < totalMatching;
  headerCheckbox.checked = selected.size === totalMatching && totalMatching > 0;
}

headerCheckbox.addEventListener('click', (e) => {
  e.preventDefault(); // we drive checked state manually
  if (selected.size < allMatchingIds.length) {
    selected = new Set(allMatchingIds); // ALL matching, not just this page
  } else {
    selected.clear();
  }
  syncHeaderCheckbox(allMatchingIds.length);
  render();
});
```

## Color Picker UX

A colour picker is a decision that cascades through the rest of the UI, not a gradient with a slider. OKLCH alongside hex matters because hex is machine-friendly but not human-predictable. OKLCH’s lightness/chroma/hue lets someone change one number and get a predictable lighter or darker shade. A live contrast-ratio readout at pick time (not buried in a later review step) kills a failing colour pair before it ever ships, and alpha needs previewing over a checkerboard on both light and dark, since transparency lies against a plain white canvas.

Let the picker generate a ten-step tonal scale (50 to 900) from the chosen hue, stepping lightness in OKLCH while holding the hue steady, so one pick becomes a usable set of tints and shades instead of a single swatch.

Do:
- Live WCAG contrast badge while picking
- Recent swatches + saved palettes
- A ten-step tint and shade scale generated from the chosen hue

Avoid:
- Previewing alpha only against white

Code (JS):

```js
function relativeLuminance(hex) {
  const [r, g, b] = hexToRgb(hex).map(c => {
    c /= 255;
    return c <= 0.03928 ? c / 12.92 : ((c + 0.055) / 1.055) ** 2.4;
  });
  return 0.2126 * r + 0.7152 * g + 0.0722 * b;
}
function contrastRatio(fgHex, bgHex) {
  const [l1, l2] = [relativeLuminance(fgHex), relativeLuminance(bgHex)]
    .sort((a, b) => b - a);
  return (l1 + 0.05) / (l2 + 0.05);
}

const ratio = contrastRatio(pickedColor, pageBackground);
badge.textContent = ratio >= 4.5 ? `Passes AA (${ratio.toFixed(1)}:1)` : `Fails AA (${ratio.toFixed(1)}:1)`;
badge.dataset.pass = ratio >= 4.5;
```

## Command Palette

Cmd+K only works if the matching is fuzzy: typing “stg” should still surface “Settings” and “Storage”, because exact substring matching returns nothing and feels broken. Group results into labeled sections (Recent, Actions, Pages) so a long flat list reads as structure, and drive the whole thing from the keyboard: arrows move the highlight, Enter runs the selection, Escape closes. Never open to a blank void; prefill recent or suggested commands so there’s a starting point before anyone types a character.

**Matches, actions and levels.** Highlight the matched letters in each result, so it is plain why stg found Settings. A fixed footer bar names the primary action for the selected row with its key (Open, Enter), and a secondary action list for the same item (Cmd+K again) shows every other action with its shortcut right-aligned. Nested commands open a sub-level with a breadcrumb at the top, and Escape steps back one level at a time; only Escape at the top level closes the palette.

Do:
- Prefill recent/suggested commands on open
- Inline spinner for async, never freeze the whole palette
- Matched letters highlighted in every result
- A footer bar naming the primary action and its key, plus a secondary action list with shortcuts

Avoid:
- Exact substring matching that returns nothing for a fair guess
- Escape inside a nested level closing the whole palette

Code (JS):

```js
// subsequence fuzzy match: "stg" matches "Settings" (s-t-...-g)
function fuzzyScore(query, target) {
  let qi = 0;
  const t = target.toLowerCase(), q = query.toLowerCase();
  for (const ch of t) {
    if (qi < q.length && ch === q[qi]) qi++;
  }
  return qi === q.length ? q.length / t.length : 0; // 0 = no match
}

function searchCommands(query, commands) {
  if (!query) return groupBy(recentAndSuggested, 'section');
  return groupBy(
    commands
      .map(c => ({ ...c, score: fuzzyScore(query, c.label) }))
      .filter(c => c.score > 0)
      .sort((a, b) => b.score - a.score),
    'section'
  );
}
```

## Context Menu

A context menu measures its available space before it opens: no room below, it flips up; no room to the right, it mirrors left; it’s always anchored to the cursor and always kept inside the viewport. Group actions by intent with dividers rather than a flat list of twelve items, and isolate anything destructive at the bottom in red. Submenus need a “safe triangle” from the cursor to the submenu so moving diagonally toward it doesn’t close it the instant the cursor leaves the parent row.

**Keyboard and touch.** Arrow keys move through the items, Right opens a submenu and Left closes it, typing a letter jumps to the next item starting with that letter, and Enter runs the item. Escape closes one submenu level at a time before it closes the menu. On touch, a long press (about 500ms) opens the same actions as a bottom sheet, in the same order and grouping.

Do:
- Group with dividers, isolate destructive in red at the bottom
- Safe-triangle hover intent toward submenus
- Arrows, first-letter type-ahead, and Escape stepping back one level at a time
- A long press on touch opens the same actions in a bottom sheet

Avoid:
- Closing a submenu the instant the cursor drifts off the row

Variant: **Safe triangle geometry, and two simpler options.** The triangle runs from the cursor’s current position (its apex) to the top and bottom corners of the submenu’s near edge. While the pointer moves inside it, the submenu stays open even as the pointer crosses the rows below; the moment the pointer steps outside, the menu switches to the row under it instantly. Nobody sees the triangle, they just never get annoyed. It is computed from pointer positions, not drawn as an element (the menu-aim technique made famous by a large retailer’s mega menu). Variant A: the safe triangle. Use when: hover-opened submenus where speed matters. Variant B: a short hover-intent delay before switching rows. Use when: a simpler build is acceptable and a small lag is fine. Variant C: open submenus on click, not hover. Use when: touch matters or the menu is rarely used, since a click menu has no diagonal problem.

Code (JS):

```js
function positionMenu(x, y, menuEl) {
  const { innerWidth: vw, innerHeight: vh } = window;
  const { offsetWidth: w, offsetHeight: h } = menuEl;
  menuEl.style.left = (x + w > vw ? x - w : x) + 'px';
  menuEl.style.top = (y + h > vh ? y - h : y) + 'px'; // flips before it clips
}

target.addEventListener('contextmenu', (e) => {
  e.preventDefault();
  positionMenu(e.clientX, e.clientY, menuEl);
  menuEl.classList.add('open');
});

// safe triangle: hold the submenu open while the pointer moves toward it
let lastX = 0, lastY = 0;
row.addEventListener('mousemove', e => {
  const movingTowardSubmenu = e.clientX > lastX && submenu.getBoundingClientRect().left > e.clientX;
  submenu.dataset.armed = movingTowardSubmenu;
  [lastX, lastY] = [e.clientX, e.clientY];
});
```

## Data Table

Sort is a three-state cycle, ascending, descending, back to the original order, not a binary toggle that loses the natural order forever. Numbers need `tabular-nums` and right-alignment so every digit lines up on the same grid; proportional left-aligned digits jitter and can’t be compared at a glance. Keep the header sticky on vertical scroll and freeze the first column on horizontal scroll, and make the whole row the click target rather than a small checkbox-only hit area. Five to seven visible columns is the ceiling before it stops being a UI problem and starts being a data-design problem. Past that, cut columns or push them behind a detail view rather than shrinking type to fit. One column has to dominate: the identity column (name, title, ID) bolder or larger than the rest, so the eye has one obvious place to land per row. Actions belong on the far right, icon-only with a tooltip or collapsed into one overflow menu, never repeated as buttons across multiple columns.

**Cells, rows and row actions.** Right-align numbers with tabular figures and left-align text: centred amounts are wrong because digits never line up, and a column of right-aligned tabular amounts reads like a receipt (it aligns the digits and makes them easy to compare, especially with decimals). Separate rows with one hairline and a hover highlight rather than zebra stripes (an opinion, see the note below). Treat row height as a decision, not padding: for example three settings, compact 40px, default 48px and comfortable 56px, which are demo values. Pin the identity columns and the header so context never leaves the screen when scrolling. An empty cell is a question (missing, zero or still loading?), so show a dash; truncate long text to one line with a tooltip on hover, and never truncate numbers. An action column on every row is noise (50 rows, 50 pencils): reveal row actions on hover or focus, give touch devices a kebab menu, and show a sort arrow only on the column that is actively sorted.

**Between 640 and 1024px.** On a tablet or a narrow laptop window, the table hides its secondary columns, and if it still does not fit it scrolls sideways inside its own region. The page itself never scrolls sideways.

**Dates people can read.** Show relative time (3 months ago) with the full date and time on hover, never raw ISO stamps such as 2026-08-14T09:32:00Z.

**Density is three things together.** Row height, padding and font size change as one set. Shrinking only the font leaves tall rows full of air around tiny text. Offer two or three named presets (comfortable, compact, dense), never a slider. Density belongs to tables and lists and never to forms, where a cramped input is harder to tap and to read. Save the choice per person and per view, since someone may want dense invoices and a comfortable inbox. Take the default from the pointer: comfortable on a touch screen, compact with a mouse.

Do:
- Sticky header + frozen first column
- Whole row as the click target
- One grid for the whole table: a real table element, or rows that share one set of column tracks (subgrid or fixed widths). A header and rows built as separate grids with content-sized tracks let the columns drift apart
- A density toggle (comfortable/compact) as a first-class per-view setting
- One identity column visually dominant; actions collapsed to the far right
- A dash for an empty cell; text truncated to one line with a tooltip on hover; numbers never truncated
- Row actions revealed on hover or focus, a kebab menu on touch devices
- A sort arrow on the active column only
- One hairline between rows plus a light hover highlight: the page background colour on the card (a warm off-white on a white card), a step lighter than a button’s hover grey
- From 640 to 1024px, secondary columns hidden and any overflow scrolling inside the table’s own region
- Relative time in the cell, with the full date on hover
- Row height, padding and font size changed together, in named presets
- Density saved per person and per view, with a default from the pointer

Avoid:
- A binary sort that loses the original order permanently
- 10+ equal-weight columns with no dominant identity column
- Centred amounts, where digits never line up
- A pencil or button repeated on all 50 rows
- A blank cell that could mean missing, zero or still loading
- A page that scrolls sideways because of a wide table
- Raw ISO timestamps in a cell
- A row hover as dark as a button or chip hover: every row the pointer crosses flashes, and a hovered row looks selected
- A density slider, or a density setting that also squeezes forms

Note: **Responsive collapse is a separate concern from desktop sort/density.** When the table has to fit a phone, shrinking the font isn’t the fix; six moves restructure it instead: **Rank** (decide which columns actually matter), **Stack** (vertical card per row), **Slot** (secondary data into an expandable area), **Label** (inline labels once headers disappear), **Reveal** (progressive disclosure for the rest), **Breakpoint** (a defined point the transform triggers at). All six match established responsive-table practice.
            **Phone-table detail.** Six columns need about 700px, so let the table own the breakpoint with one container query (`@container (max-width: 700px)`), not a screen-width media query; the same table then also collapses inside a narrow desktop side panel (it turns into cards there). The six moves in full: **Rank**, decide by use, not by position, which columns survive (identity, value, state); the ID column goes first, because nobody reads it on a phone. **Stack**, two lines per row with the name left and the amount right and status and due date underneath, so each row reads as one thumb-sized unit; do not scroll sideways, and avoid full cards because they kill comparison. **Slot**, keep the amount in one right-aligned slot so it is still a column of numbers (tabular digits). **Label**, label only the ambiguous (“Due Mar 4” needs a label, a dollar amount does not), and move sorting into a control. **Reveal**, hidden is not deleted: tap a row to expand two more fields in place (invoice ID, notes, actions), and open the full record in a bottom sheet, never a new page for a quick look. **Breakpoint**, the container query above. Where this wording of Stack and Slot differs from the shorthand in the paragraph above, this is the fuller version. The 700px figure is a demo number tied to six columns, not a rule. Prioritising columns, two-line stacked rows, bottom sheets and container queries are all standard responsive-table practice.

Variant: **Phone table, three variants held.** A: scroll sideways inside the table’s own frame. Use when: you need the whole table structure kept and the alternative is cramming the columns. B: Stack as a vertical card per row (the six-move shorthand above; a narrow side panel turns into cards too). Use when: the container is narrow and the columns can restack. C: two-line stacked rows with no full cards (the phone-table detail, which says full cards kill comparison and not to scroll sideways). Use when: rows have to stay comparable at a glance. Cards or no cards, use whichever fits the content.

Note: **Zebra stripes are an opinion, not a rule.** One view holds that stripes fight the content (every other row competes for attention for no reason), so it prefers one hairline between rows plus a hover highlight, and keeps stripes for very wide rows (12 columns). The case against stripes: they make the hover state ambiguous and the design heavier. Many table guidelines still recommend stripes for scanning long rows, so do not treat the hairline-plus-hover advice as settled.

Code (JS):

```js
// tri-state sort: null -> asc -> desc -> null (original order)
function nextSortState(current) {
  return current === null ? 'asc' : current === 'asc' ? 'desc' : null;
}

function sortRows(rows, originalOrder, col, dir) {
  if (dir === null) return originalOrder; // third click restores it
  const sign = dir === 'asc' ? 1 : -1;
  return [...rows].sort((a, b) => sign * (a[col] > b[col] ? 1 : -1));
}
```

Code (CSS: cells, rows, actions, phone breakpoint):

```css
/* cells: a dash for empty, one line with a tooltip, numbers never truncate */
td.text { max-width: 220px; overflow: hidden; text-overflow: ellipsis; white-space: nowrap; } /* put the full text in the title attribute */
td.num  { text-align: right; font-variant-numeric: tabular-nums; } /* no ellipsis on numbers, ever */
td:empty::before { content: '\2013'; color: var(--text-muted); } /* an empty cell is a question: answer it with a dash */

/* rows: one hairline plus a hover highlight, no zebra (an opinion, see the note above) */
tbody tr { border-bottom: 1px solid var(--border); }
tbody tr:hover { background: var(--surface-hover); } /* light: the page background on the card, never a button's hover grey; a selected row gets its own tint */
.row-compact { --row: 40px; } .row-default { --row: 48px; } .row-comfortable { --row: 56px; } /* demo values */

/* actions: revealed on hover or focus, a kebab on touch; sort arrow on the active column only */
.row-kebab { display: none; }
.row-actions { opacity: 0; }
tr:hover .row-actions, tr:focus-within .row-actions { opacity: 1; }
@media (hover: none) { .row-actions { display: none; } .row-kebab { display: inline-flex; } }
th:not([aria-sort="ascending"]):not([aria-sort="descending"]) .sort-arrow { visibility: hidden; }

/* phone: the table owns the breakpoint (six columns need about 700px), a container query, not a screen width */
.table-host { container: invoices / inline-size; }
@container invoices (max-width: 700px) {
  .invoice-row { display: grid; grid-template-columns: 1fr auto; } /* name left, amount right */
  .invoice-row .meta { grid-column: 1 / -1; } /* status and due date underneath: two lines per row */
}
```

## Destructive Actions

Name the action on the button itself: “Delete project” instead of a generic “Yes”, because the verb is the actual warning and nobody reads “are you sure?” Hold-to-confirm turns the gesture itself into the safeguard: a ring fills over roughly 300ms of a held press, and releasing early cancels outright. Never place a destructive button where a confirm button usually lives, since muscle memory clicks the familiar spot without reading it, and spend red only on real destruction; a red logout button cries wolf and makes the real delete look routine.

**Quiet on the page, loud in the dialog.** On the page, a destructive control stays quiet: a ghost button, a text button or an item in the overflow menu, above all when it repeats on every row of a list. Solid red belongs only on the confirming button inside the dialog, the one moment the person has chosen to destroy something.

**Quiet, never hidden.** Quiet styling is not concealment. A cancel subscription or close account path stays a plain, findable text link on the page where people expect it (billing or account settings), never buried three menus deep, removed, or routed through a phone call to stop people leaving.

Do:
- Hold-to-confirm as the actual safeguard, not a dialog
- Cooldown/grace period for genuinely irreversible deletes
- A ghost, text or overflow-menu Delete on the page, with solid red only on the confirming button in the dialog

Avoid:
- Spending red on anything other than real destruction
- A solid red Delete button repeated on every row
- A cancel or close account path hidden or removed to stop people leaving

Code (CSS + JS):

```css
.hold-confirm { position: relative; overflow: hidden; }
.hold-confirm .ring {
  position: absolute; inset: 0;
  background: rgb(192 57 43 / .25);
  transform: scaleX(0); transform-origin: left;
  transition: transform 300ms linear;
}
.hold-confirm.holding .ring { transform: scaleX(1); }

let timer;
btn.addEventListener('pointerdown', () => {
  btn.classList.add('holding');
  timer = setTimeout(() => deleteProject(), 300); // matches the ring's transition
});
['pointerup', 'pointerleave'].forEach(ev =>
  btn.addEventListener(ev, () => {
    clearTimeout(timer); // released early, cancelled
    btn.classList.remove('holding');
  })
);
```

## Disabled Buttons

A disabled button drops out of the tab order entirely, so keyboard users skip past it and a screen reader stays silent about the block. Pointer events are also dead on a disabled element, so a tooltip meant to explain the block can never fire; the reason is unreachable by design. The fix is keeping the button live and validating on click: flag the fields actually blocking submission and move focus to the first one, so the path forward is visible instead of a mystery.

Do:
- Busy state (spinner + `aria-busy`) mid-request, not disabled
- Focus moves to the first blocking field

Avoid:
- Leaving users to guess why submit won’t fire

Variant: **Disabled buttons, two variants.** Variant A: keep the button live and validate on click, moving focus to the first blocking field (this entry). Use when: the block is something the person can fix in the form in front of them. Variant B: a real disabled state, muted through the project tokens, with a not-allowed cursor and aria-disabled (which, unlike the disabled attribute, keeps the button focusable), always with the reason written beside it. Use when: the block is a known state the form cannot fix, such as a plan limit or a missing permission. The full state list is in Interactive State and Affordance (entry 24). Both are kept on purpose.

Variant: **Single-field composers, a third variant.** Variant C: in a single-field message composer (a chat or prompt input), send stays inactive, muted but visible in place, until the field has content, and turns active on the first character. Use when: the only thing blocking send is an empty message, which explains itself, and validating an empty send on click would only produce an error for nothing. Variants A and B still hold for forms. All three are kept on purpose.

Code (JS):

```js
submitBtn.addEventListener('click', () => {
  const invalid = [...form.querySelectorAll(':invalid')];
  if (invalid.length) {
    invalid.forEach(f => f.classList.add('field-error'));
    invalid[0].focus(); // path forward is visible, not guessed
    return;
  }
  submitBtn.setAttribute('aria-busy', 'true'); // busy, not disabled
  submit().finally(() => submitBtn.removeAttribute('aria-busy'));
});
```

## Drag and Drop

A grabbed item needs to feel like it left the surface: confirm the lift with a slight scale-up, a deeper shadow, and a small tilt together, all at once. Drop zones should speak first: reveal where the item will land before release, not after, using an insertion line to slot between items or a filled highlight to land inside a whole column. On structured surfaces (a kanban board), snap to the nearest valid slot rather than free positioning, and pair every drop with a short undo toast so a wrong move costs one click, not a redo.

**Pickup and spring-loading.** The pickup also shows in the cursor (a grabbing hand) and at the origin, where a faded ghost of the item stays until the drop, so the person can see where it came from and where it returns if they cancel. When a drag hovers over a closed folder or a collapsed group, open it after about 600ms, so an item can be dropped deep into a tree in one trip.

Do:
- Reveal the exact drop target before release
- Short undo toast after every drop
- A grabbing cursor plus a faded ghost left at the origin
- Closed folders open after about 600ms of hover mid-drag

Avoid:
- Making a wrong drop permanent with no way back

Variant: **Drop placeholder, two variants.** Variant A: an insertion line between items. Use when: lists of short, uniform rows, where a line is enough. Variant B: a placeholder the exact height of the dragged card (a 96px card opens a 96px slot), so the column opens once and nothing else moves. Use when: kanban cards of varying height, where a thin line makes every card below jump on drop. Both kept on purpose.

Code (JS):

```js
card.addEventListener('dragstart', () => {
  card.classList.add('lifted'); /* CSS: scale(1.03) + shadow + slight rotate */
});
card.addEventListener('dragend', () => card.classList.remove('lifted'));

zone.addEventListener('dragover', (e) => {
  e.preventDefault();
  zone.classList.add('drop-target'); // shows the insertion line / fill before drop
});
zone.addEventListener('dragleave', () => zone.classList.remove('drop-target'));

zone.addEventListener('drop', () => {
  const originalZone = card.parentElement;
  moveCardTo(card, zone); // snap to nearest valid slot
  showUndoToast(() => moveCardTo(card, originalZone), 5000);
});
```

## Dropdown Design

The trigger needs to be obviously clickable: a real touch target (~48px), a visible caret, and a genuine hover state, not a 30px box with a faint border. Flip the menu open direction when there isn’t room below so it never clips off-screen, wire up full keyboard support (arrows, Enter, Esc), and once a list passes roughly ten items add a search field instead of leaving people to scroll-hunt. Animate the open around 150ms, fast enough to feel instant, slow enough to read as deliberate rather than a hard cut. Past about a hundred items, virtualise the list: render only the rows in view plus a small buffer, so opening and typing stay instant.

Six common dropdown mistakes, in full. **1. Type to filter.** Any list past about 10 rows needs a search field on top; in the demo a 195-country list takes 11.5 seconds of scrolling against 1.4 seconds with three letters typed. **2. Typed dates.** Use a text field that parses plus a month and year jump, because a calendar that opens on today makes a 1994 birthday cost about 390 presses of one arrow (see Date Pickers). **3. Stay open on pick.** A multi-select uses checkboxes, a live count and an explicit Done button, instead of closing and reopening after each pick. **4. Collision-aware.** Render the menu in a portal outside the clipping card, so `overflow: hidden` cannot cut it off, and flip it up when the space below runs out. **5. Reasons, not grey.** A disabled option should show the blocker inline and the one action that clears it. **6. No menu under five options.** Use a segmented control or radios: one tap, nothing hidden.

Do:
- Full keyboard support (arrows/Enter/Esc)
- Search once the list passes ~10 items
- Virtualise lists longer than about a hundred items
- Multi-select stays open: checkboxes, a live count, an explicit Done
- Fewer than ~5 options → segmented control or radios, not a dropdown at all
- Menu rendered in a portal so a clipping parent cannot cut it off, and flipped up when there is no room below
- A disabled option shows the blocker inline and the one action that clears it
- The caret sits 5 to 10px in from the trigger’s right edge (6px is the default; never the browser default of about 3px, and never 12px or more, which looks detached), with about 24px of right padding so the selected text never runs under it; set it once for every select in the app

Avoid:
- An open animation dragging past ~150ms
- A long list with no type-to-filter (195 countries: 11.5 seconds of scrolling against 1.4 seconds of typing)
- A greyed-out option with no reason given
- A caret jammed against the right edge, or text running under it

Variant: **Variants held here.** Search: add a search field once a list passes about 10 items. Use when: people would otherwise scroll-hunt a long list (the demo’s 195-country list). Field Control Thresholds holds the other variant, a searchable combobox from 16 options. Open animation: about 150ms. Use when: the dropdown sits in a dense productivity UI (Animation Timing, variant B). Both are kept on purpose.

Code (JS):

```js
function openDropdown(trigger, menu) {
  const rect = trigger.getBoundingClientRect();
  const opensUp = rect.bottom + menu.offsetHeight > window.innerHeight;
  menu.style.top = opensUp ? 'auto' : '100%';
  menu.style.bottom = opensUp ? '100%' : 'auto';
  menu.classList.add('open'); /* CSS: transition 150ms ease */
}

menu.addEventListener('keydown', (e) => {
  if (e.key === 'ArrowDown') moveHighlight(1);
  if (e.key === 'ArrowUp') moveHighlight(-1);
  if (e.key === 'Enter') selectHighlighted();
  if (e.key === 'Escape') closeDropdown();
});

// collision-aware: portal the menu out of the clipping card, then position it from the trigger's rect
document.body.appendChild(menu); // overflow: hidden on the card can no longer cut it off

// reasons, not grey: keep a disabled option in the list, with the blocker and the fix inline
// <li aria-disabled="true">Export <small>Needs a paid plan. <a href="/billing">Upgrade</a></small></li>
```

## Filter Chips

Every chip needs three visually distinct states: idle, active (filled + check), disabled (dimmed), because if active looks like idle the filter reads as broken. The combination logic should be legible: OR within a group widens the net, AND across groups narrows it. Update the result count on the same frame as the tap, since a number that doesn’t move reads as “nothing happened” and gets tapped twice. Always ship one clear-all reset paired with a live count, and let overflowing chips scroll horizontally with an edge fade rather than wrapping into a wall.

**Count on the button, filters in view.** In a filter panel or sheet, put the live count on the apply button itself (Show 312 results), so the number and the action are one target. At zero the button says so (0 results) and the panel names the filter that emptied the list, so someone loosens it before applying their way into an empty page. Once applied, the active filters stay pinned above the results as chips, each with its own remove control, never hidden inside a closed panel.

Do:
- Result count updates the same frame as the tap
- Single clear-all reset with a live count
- Live count on the apply button (Show 312 results), with zero named before applying
- Applied filters pinned above the results, each removable on its own

Avoid:
- Active chips that look identical to idle ones

Code (JS):

```js
const active = { colors: new Set(), sizes: new Set() }; // OR within a group

function matches(item) {
  return Object.entries(active).every(([group, values]) => // AND across groups
    values.size === 0 || values.has(item[group])
  );
}

function applyFilters() {
  const matching = allItems.filter(matches);
  countEl.textContent = `${matching.length} matching`; // same frame as the tap
  render(matching);
}
clearAllBtn.addEventListener('click', () => {
  Object.values(active).forEach(s => s.clear());
  applyFilters();
});
```

## Hover Trap

Touch has no hover, so mobile browsers fake one: the first tap gets spent “becoming” a sticky hover state instead of firing the actual action. Never bury a primary action behind hover; it should only ever reveal secondary extras. Gate hover styles with the `hover: hover` media feature rather than sniffing the user agent, since that correctly handles a hybrid touch+mouse laptop where user-agent sniffing gets it wrong. Pad the tappable hit area to 44px even when the visible glyph stays smaller.

Hover never sets off heavy behaviour: no autoplaying video, no sound, no large download and no layout that jumps, just because a cursor passed over something on its way somewhere else.

Do:
- Primary actions stay reachable without hover
- Pad tap targets to 44px, glyph can stay small

Avoid:
- Hiding a primary action behind a hover-only reveal
- A video that autoplays when the cursor passes over a card

Code (CSS):

```css
/* the spec-correct way to detect real hover support */
@media (hover: hover) {
  .card-actions { opacity: 0; }
  .card:hover .card-actions { opacity: 1; }
}
/* touch devices never match the query above, actions stay visible */
.card-actions {
  min-width: 44px; min-height: 44px; /* hit area, not the icon itself */
}
.card-actions svg { width: 20px; height: 20px; } /* glyph stays small */
```

## Inline Editing

Editable text has to whisper its affordance before the click, a pencil icon on hover, a soft background tint, or people file support tickets just to rename something. Keep every pixel identical during the swap from text to input: same font, size, and padding, with only the border going from transparent to accent, so nothing visibly jumps. Enter commits and Escape cancels everywhere; blur is the one genuinely contested behaviour, so pick a single rule for it and never break it inside the same product.

Do:
- Enter commits, Esc cancels, one consistent blur rule
- Save optimistically, roll back with the draft kept on failure

Avoid:
- Zero affordance that hides that a field is editable

Code (JS):

```js
let lastValue = input.value;
function startEdit() { field.classList.add('editing'); input.readOnly = false; input.select(); }
function endEdit() { field.classList.remove('editing'); input.readOnly = true; }

async function commit() {
  const next = input.value;
  lastValue = next; endEdit(); // optimistic, updates before the server confirms
  try { await save(next); }
  catch { input.value = lastValue; showError('Save failed, draft kept'); }
}
function cancel() { input.value = lastValue; endEdit(); }

field.addEventListener('click', startEdit);
input.addEventListener('keydown', (e) => {
  if (e.key === 'Enter') commit();
  if (e.key === 'Escape') cancel();
});
input.addEventListener('blur', commit); // pick ONE rule, keep it everywhere
```

## Live Cursors

The server typically streams roughly 10 cursor positions a second while the screen redraws at 60fps; interpolating between ticks is what makes cursors glide instead of visibly teleporting between discrete points. Hash each user’s colour from their ID rather than assigning it randomly per session, so the same person keeps the same colour across visits and identity is trackable from the corner of an eye. When someone selects an element, lock it and outline it in their colour immediately: two people editing the same shape at once is a corrupted shape.

**Presence, tags and follow.** Show who is here as a stack of about three avatars plus a count (+4), rendered the moment someone joins, before they move or type. A locked object carries a small tag in the editor’s colour (Maya is editing), not just an outline. Clicking a collaborator’s avatar enters follow mode: your viewport tracks their pans and zooms, a frame in their colour around the canvas shows you are following, and any pan of your own or Escape stops it.

Do:
- Interpolate between server ticks for smooth movement
- Stable per-user colour hashed from ID
- An avatar stack of about three plus +N, shown the moment someone joins
- Follow mode from an avatar click, with an obvious way out

Avoid:
- Two users editing the same locked element at once

Variant: **Editing locks, two variants.** Variant A: a hard lock with an outline and a name tag in the editor’s colour (this entry). Use when: discrete objects such as shapes or cards, where two edits at once corrupt the object. Variant B: a soft lock (the tag shows, editing stays possible) or live merging of changes. Use when: text and fields, where edits can be merged and a hard lock only blocks people. Both kept on purpose.

Code (JS):

```js
const cursors = new Map();

function onServerTick(id, x, y) {
  const c = cursors.get(id) ?? { x, y, targetX: x, targetY: y, color: hashColor(id) };
  c.targetX = x; c.targetY = y;
  cursors.set(id, c);
}

function raf() {
  for (const c of cursors.values()) {
    c.x += (c.targetX - c.x) * 0.25; // eases toward the latest server tick
    c.y += (c.targetY - c.y) * 0.25;
  }
  renderCursors(cursors);
  requestAnimationFrame(raf);
}
raf();
```

## Modal Hierarchy

The first question is always “does this block the user?” A modal takes over the screen with a full scrim and should be reserved for critical or destructive choices that genuinely must be answered before anything else. A bottom sheet is the mobile-first default for non-blocking flows. A drawer is edge-anchored and used for navigation, dimming only the area it covers. A popover anchors to its trigger, stays small (~200px), and is for lightweight menus, never a blocking flow. Reaching for a modal when a popover would do adds friction to something routine.

**Motion.** A modal enters with a scale from about 0.96 to 1 plus a fade, ease-out, over about 200ms, with its transform origin set to the trigger or the centre. It exits faster, about 150ms, with the reverse. Its content follows the container with a short stagger of about 30 to 50ms, so the title lands before the actions (Animation Timing).

Do:
- Modals reserved for critical/destructive decisions only
- Popovers anchored to their trigger, small and contextual
- Enter at about 200ms (scale 0.96 to 1 plus fade), exit faster at about 150ms

Avoid:
- A full-screen modal for a routine, non-blocking action

Variant: **Behind the overlay, two variants.** Variant A: dim the page with a scrim (this entry). Use when: the overlay must be answered first and the page behind is noise. Variant B: blur the page lightly (about 8 to 12px) with little or no dimming. Use when: a lightweight overlay such as a command palette or quick switcher, where the page behind should stay recognisable. Keep the blur functional and light enough to read the page through; frosted glass on panels that block nothing is decoration. Both kept on purpose.

Code (JS):

```js
function pickOverlay({ blocksUser, isNavigation, anchoredToTrigger }) {
  if (blocksUser) return 'modal';          // critical/destructive only
  if (isNavigation) return 'drawer';       // edge-anchored, dims only its area
  if (anchoredToTrigger) return 'popover'; // small, contextual, ~200px
  return 'sheet';                          // mobile-first default, non-blocking
}
```

## Peak-End Rule

The brain doesn’t average an experience. It stores the most intense moment (the peak) and the final moment (the end), then judges the whole flow from those two points alone. Two flows with an identical average satisfaction are remembered completely differently depending on how they finish. Engineer at least one intentional peak (a surprise, a moment of delight) and make sure the ending lands on a high note rather than a flat confirmation. The reverse also holds, and a broken final step tanks the memory of an otherwise smooth flow.

Do:
- Engineer one deliberate peak partway through a flow
- End on a celebratory note, not a flat confirmation

Avoid:
- Spreading effort evenly while the finish gets neglected

Code (JS: flow annotation):

```js
// annotate the flow explicitly, the peak and end are design decisions,
// not something to discover after the fact
const onboardingFlow = [
  { step: 'Welcome' },
  { step: 'Connect calendar' },
  { step: 'AI setup', peak: true, note: 'pre-fills from their own site, the surprise' },
  { step: 'Done', end: true, note: 'a real win shown, not a flat "Setup complete"' },
];
```

## Search Experience System

Placeholder copy is the first onboarding moment: “Search” tells someone nothing, “Search by name, SKU, or brand” tells them everything they can look for. An empty field isn’t actually empty: load recent searches the moment the bar gets focus so one tap refills it. Rank autocomplete by clicks rather than alphabet and tag each suggestion with a category badge, keep the whole flow keyboard-driven, and treat a zero-results screen as a recovery moment (popular searches, category jumps) rather than a dead end.

**Search first on lookup pages.** On a list page people open to find one record (a customer, an order, an invoice), search is the primary action: the widest, most prominent control at the top, ahead of filters and ahead of Create. Keep autocomplete to a few strong suggestions, about five, rather than ten; past that, people start reading instead of picking.

**Search on a phone.** Tapping the search bar opens a full-screen sheet with the field focused, the keyboard up, recent searches and suggested options listed underneath, and a clear way back. An inline dropdown squeezed between the keyboard and the top of the screen leaves room for two suggestions at most. On the results screen, the main view switch (map and list, for example) floats as one pill near the bottom, inside thumb reach and above the safe area, never as tabs at the top.

**Make the field look like search.** A search box that looks like an email field does not get found. Put a magnifier icon on the left, inside the field, because people spot the shape before they read. The placeholder says what can be searched (Invoices, people, files), never just Search. Show the shortcut on the right (Cmd+K or /) and make it work from anywhere on the page. Show results while typing, after a pause of 150 to 200ms, and highlight the letters that matched. A clear button appears once there is text. **Escape works in two steps:** the first press clears the text, the second closes the results. A placeholder is not a name, so the field still needs a label for screen readers.

Do:
- Recent searches surfaced the moment the bar gets focus
- Zero-result screens offer a real recovery path
- Search as the most prominent control on a page people open to find one record
- On a phone, a full-screen focused search sheet with recent searches, and a floating view switch in the thumb zone
- A magnifier on the left and a placeholder that names what is searchable
- Results after a 150 to 200ms pause, with matches highlighted
- Escape clears first, then closes

Avoid:
- A bare “No matches” dead end
- Ten autocomplete suggestions where five strong ones would do
- A bare Search placeholder in a box that looks like any other field

Code (JS):

```js
searchInput.addEventListener('focus', () => {
  if (!searchInput.value) showResults(getRecentSearches()); // not actually empty
});

searchInput.addEventListener('keydown', (e) => {
  if (e.key === 'ArrowDown') moveHighlight(1);
  if (e.key === 'ArrowUp') moveHighlight(-1);
  if (e.key === 'Enter') selectHighlighted();
  if (e.key === 'Escape') closeResults();
});

function renderResults(results, query) {
  if (results.length === 0) {
    return renderZeroState({ popular: getPopularSearches(), query }); // recovery, not a dead end
  }
  render(results.sort((a, b) => b.clickCount - a.clickCount)); // ranked by usage, not A-Z
}
```

## Star Rating

Stars should fill ahead of the cursor on hover so someone sees the value they’re about to commit, and snap back to the saved rating when the pointer leaves without clicking. A naive build leaves it stuck on the last hovered star. Averages need fractional fill: a 4.4 renders as four full stars plus a fifth clipped to 44%, since rounding up to five full stars misrepresents the real score. Stagger the fill roughly 30ms per star left to right on commit; popping all five at once reads as flat.

Do:
- Fractional fill for real averages (4.4 → 5th star at 44%)
- Preview snaps back to saved value on pointer-leave
- Optionally, one continuous indicator (a ring filled to 4.4 of 5) beside the stars in a rating summary

Avoid:
- Rounding a 4.4 average up to a full 5 stars

Code (CSS + JS):

```css
.star {
  background: linear-gradient(90deg, var(--star-fill) var(--fill, 0%), var(--star-empty) var(--fill, 0%));
}

function renderAverage(avg) {
  stars.forEach((star, i) => {
    const fill = Math.max(0, Math.min(1, avg - i)) * 100;
    star.style.setProperty('--fill', fill + '%'); // 4.4 -> stars 1-4 at 100%, star 5 at 40%
  });
}

row.addEventListener('pointerleave', () => renderAverage(savedRating)); // snap back, don't stay stuck
star.addEventListener('pointerenter', (i) => previewFill(i));
```

## Swipe Actions

Swipe actions are invisible UI, and without a discovery hint, most people never find them at all. Destructive swipes need real friction: an instant full-swipe delete is a data-loss bug waiting to happen, so reveal the action button on a partial swipe and require a tap (or a full swipe plus an undo toast) to actually commit. Colour-code consistently by consequence across every list in the app, and never make swipe the only path; a long-press menu or a detail-view button needs to reach the same actions.

**Feel, direction and discovery.** Past the reveal point, add rubber-band resistance so the row moves less than the finger, and when it crosses the commit line give a small pop (the action icon scales up) plus one haptic tick, so the person knows releasing now commits. Map direction to consequence the same way in every list: one direction for safe actions (right to archive or mark read), the other for destructive ones (left to delete). Teach the hidden gesture once: on the first visit, peek the first row open by about 60px and let it settle back, then never again.

Do:
- Reveal on partial swipe, require a tap or undo to commit
- Always ship a non-swipe fallback path
- Rubber-band resistance, then a pop plus one haptic tick at the commit line
- One direction for safe actions and the other for destructive ones, in every list
- A one-time peek of the first row to teach the gesture

Avoid:
- An instant full-swipe delete with no undo

Code (JS):

```js
let startX = 0;
row.addEventListener('touchstart', (e) => startX = e.touches[0].clientX);

row.addEventListener('touchmove', (e) => {
  const dx = e.touches[0].clientX - startX;
  row.style.transform = `translateX(${Math.min(0, dx)}px)`; // reveal only, doesn't commit
});

row.addEventListener('touchend', (e) => {
  const dx = e.changedTouches[0].clientX - startX;
  if (dx < -80) row.classList.add('action-revealed'); // tap the button to actually delete
  else row.style.transform = '';
});
```

## Tooltip Design

A 300ms delay before a hover tooltip appears stops it firing on every accidental cursor graze. Anchor it to its trigger with an arrow, since a floating label with no arrow above a row of icons leaves people guessing which element it describes. Flip to the opposite side near a viewport edge so it never clips off-screen, and make it dismissible from every direction: mouse-leave, Escape, blur, and an outside tap. Keep the copy tight: cap the width around 300px and hold it to one sentence.

Show the same content on keyboard focus, not only on hover, so someone tabbing through the page gets it too. Make it add something the label does not already say: a tooltip reading Delete on a button labelled Delete is noise, while Deletes the file for everyone in the workspace earns its place.

Where an action has a keyboard shortcut, repeat it in the tooltip, right-aligned in a muted key cap (Bold, Cmd+B), so every hover teaches the faster path (Keyboard Shortcuts).

**Leaving, moving on and touch.** Close about 100ms after the pointer leaves, so a small slip does not make it flicker. Once one tooltip is open, the next icon in the same toolbar shows its own at once, with no second wait. Sit the tooltip 6 to 8px from its trigger, and flip it so it never covers that trigger. Let the pointer move onto the tooltip without it closing. Touch screens have no hover, so nothing essential can live only in a tooltip: put it on the page.

Do:
- ~300ms delay before showing, arrow-anchored
- Dismissible via mouse-leave, Esc, and outside tap
- The same tooltip on keyboard focus as on hover
- The action’s shortcut repeated in its tooltip
- A close delay of about 100ms, and no delay between neighbouring icons
- 6 to 8px between the tooltip and its trigger

Avoid:
- Documentation-length copy crammed into one tooltip
- A tooltip that repeats the control’s own label
- Essential information that exists only on hover

Variant: **Hover delay, two variants.** Variant A: about 300ms (this entry). Use when: icon-only controls, where the tooltip is the label people need. Variant B: about 500ms. Use when: labelled controls where the tooltip only adds a shortcut or a detail, so it stays out of the way of people who already know it. Both kept on purpose.

Variant: **How much text, two variants.** Variant A: a label and a shortcut only, about 240px wide at 13px, with anything longer moved to a popover. Use when: icon toolbars and dense tools. Variant B: up to one short sentence, about 300px wide (this entry). Use when: one consequence has to be explained, such as who is affected by a delete. Both kept on purpose.

Code (JS):

```js
let showTimer;
trigger.addEventListener('mouseenter', () => {
  showTimer = setTimeout(() => positionAndShow(trigger, tooltip), 300);
});
trigger.addEventListener('mouseleave', () => { clearTimeout(showTimer); hide(tooltip); });

function positionAndShow(trigger, tooltip) {
  const rect = trigger.getBoundingClientRect();
  const clipsRight = rect.right + tooltip.offsetWidth > window.innerWidth;
  tooltip.dataset.side = clipsRight ? 'left' : 'right'; // flips near an edge
  tooltip.classList.add('show');
}
document.addEventListener('keydown', (e) => { if (e.key === 'Escape') hide(tooltip); });
```
