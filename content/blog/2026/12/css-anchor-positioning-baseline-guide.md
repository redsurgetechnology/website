---
title: "CSS Anchor Positioning Is Baseline: No-JS Tooltips and Popovers in 2026"
date: "2026-12-16T10:00:00.000Z"
excerpt: "Anchor positioning hit Baseline on December 8, 2026. Here's the five-property API, working tooltip code, anchored container queries for arrow flips, and what still needs JavaScript."
cover_image: "/images/blog/uploads/css-anchor-positioning-baseline-guide.webp"
seo_title: "CSS Anchor Positioning Is Baseline: No-JS Tooltips (2026)"
seo_description: "CSS anchor positioning became Baseline on Dec 8, 2026. Learn position-area, position-try-fallbacks, anchor-size, position-visibility, and what still needs JS."
author_name: "Collin Stewart"
tags:
  - CSS
  - Anchor Positioning
  - Web Development
  - Frontend
  - HTML
category: "CSS"
reading_time: 14
featured: false
no_index: false
---

On December 8, 2026, Firefox 162 shipped CSS anchor positioning. That single release closed the last browser gap, and anchor positioning became **Baseline Newly Available** across Chrome, Edge, Safari, and Firefox.

If you've been waiting to drop Floating UI from your tooltip, this is the moment. If you haven't been paying attention to anchor positioning at all, this is the moment to start, because the thing it replaces is one of the most duplicated pieces of JavaScript in front-end codebases.

A quick note for anyone who read our [CSS Wrapped 2026 breakdown](/blog/css-wrapped-2026-features-guide) when it published on December 9: that post listed anchor positioning as Chrome/Safari with Firefox lagging. That was accurate for December 7. It isn't accurate anymore — Firefox shipped it the day before, and the Baseline stamp followed.

## Quick answer: can you ship anchor positioning today?

| Your situation                               | Verdict                                                                          |
| -------------------------------------------- | -------------------------------------------------------------------------------- |
| Tooltip / popover anchored to a button       | **Yes.** This is the main use case.                                              |
| Dropdown menu anchored to a trigger          | **Yes.** Pair with the Popover API.                                              |
| Anchored element that must flip on overflow  | **Yes.** `position-try-fallbacks` handles it.                                    |
| Tooltip that follows the cursor              | **No.** Still needs JavaScript.                                                  |
| Anchored to a text selection range           | **No.** Virtual anchors aren't in the spec.                                      |
| Anchored to a canvas coordinate              | **No.** Same reason.                                                             |
| You need programmatic repositioning          | **No.** There's no imperative API.                                               |
| Users on Safari below 27 or Chrome below 157 | **Check your analytics.** Those are the versions that earned the Baseline stamp. |

**The one-sentence version:** anchor positioning replaces the positioning half of Floating UI and Popper, and it does that well. It does not replace the virtual-element half.

## What Baseline actually means here

Baseline _Newly Available_ is the label the Web Platform Dashboard uses when a feature has shipped in all three major engines. It doesn't mean every browser version ever made supports it — it means the current release of each engine does.

The versions that earned the stamp:

| Engine        | Version | Date               |
| ------------- | ------- | ------------------ |
| Chrome        | 157     | November 3, 2026   |
| Edge          | 157     | November 5, 2026   |
| Safari        | 27      | September 14, 2026 |
| Safari on iOS | 27      | September 14, 2026 |
| Firefox       | 162     | December 8, 2026   |

There's an important nuance. Firefox shipped the core anchor positioning properties earlier in 2026 — Firefox 147 in January had `anchor-name`, `position-anchor`, `position-area`, `position-try-fallbacks`, and `anchor-size()`. So the mechanics have been usable in Firefox since January. The December 8 Baseline date is about **convergence on details**, not first availability. Chrome had partial support back in version 125 in 2024.

That's worth understanding because it explains why you'll find conflicting browser support tables: some sites say Firefox 147, some say Firefox 162, and they're both describing real things. For production decisions, treat December 8, 2026 as the date the whole feature set is safe to depend on without polyfills.

Anchor positioning was also carried over as an Interop 2026 focus area from Interop 2025 — the browsers were actively fixing interop gaps in it all year. That's what pushed it to convergence.

`anchor-scope` is Baseline too (since January 2026), which matters if you're building reusable components. More on that below.

## The API is five properties, not fifty

Anchor positioning sounds like a big surface area. It isn't. You can build a working tooltip with three declarations.

### 1. `anchor-name` — mark the anchor

```css
.tooltip-trigger {
  anchor-name: --tooltip;
}
```

The value is a dashed ident. It's a name, not a selector, and it's local to the document unless you scope it.

### 2. `position-anchor` — point the positioned element at it

```css
.tooltip {
  position: absolute;
  position-anchor: --tooltip;
}
```

Now the tooltip knows which element it belongs to. Note that the tooltip doesn't need to be a child of the trigger. It can be anywhere in the DOM — end of `<body>`, inside a portal, inside a popover in the top layer. That's the whole point.

### 3. `position-area` — say where it goes

```css
.tooltip {
  position-area: top;
}
```

`position-area` works on a **9-cell grid** with the anchor in the centre. You describe which cell (or cells) the positioned element should occupy relative to that centre. `top`, `bottom`, `left`, `right`, `center`, and the logical equivalents `block-start`, `block-end`, `inline-start`, `inline-end`.

You can also span cells. `position-area: top span-inline-end` puts the tooltip above the anchor and extends it to the right — useful for aligning a dropdown menu's left edge with its trigger.

### 4. `position-try-fallbacks` — what to do when it doesn't fit

```css
.tooltip {
  position-try-fallbacks: flip-block, flip-inline;
}
```

`flip-block` flips the element to the opposite side on the block axis if the preferred area would overflow the viewport. `flip-inline` does the same on the inline axis. You can chain them: try the preferred position, then `flip-block`, then `flip-inline`, then `flip-block flip-inline`.

There's also `position-try-order` if you'd rather pick the option with the most available space rather than strictly following the declaration order.

### 5. `anchor-size()` — size relative to the anchor

```css
.tooltip {
  max-inline-size: calc(anchor-size(width) * 2);
}
```

`anchor-size(width)` resolves to a length equal to the anchor's width. Useful for matching widths (dropdown menus that match their trigger) or capping growth.

## A working tooltip, line by line

Here's the whole thing. No JavaScript.

```html
<button class="trigger" aria-describedby="tip">?</button>

<div id="tip" class="tooltip" role="tooltip">
  Applies to orders placed after 1 November.
</div>
```

```css
.trigger {
  anchor-name: --tip;
}

.tooltip {
  position: absolute;
  position-anchor: --tip;
  position-area: top;
  margin-block-end: 0.5rem;
  position-try-fallbacks: flip-block, flip-inline;

  background: hsl(220 20% 12%);
  color: white;
  padding: 0.5rem 0.75rem;
  border-radius: 0.375rem;
  font-size: 0.875rem;
  max-inline-size: 24ch;
}
```

That's a tooltip that positions itself above the button, flips below if there isn't room, flips horizontally if it would clip at the side, and repositions automatically when the user scrolls or resizes the window.

The scroll and resize part is the bit that's easy to underestimate. A JavaScript positioning library attaches scroll listeners and `ResizeObserver` instances to keep the element in place. The browser does that natively here because it already knows about layout changes. On a page with a long scrolling body, that's a meaningful amount of work you've just deleted.

## Making it a popover

For anything that needs to appear above everything else — dropdowns, context menus, popovers — pair anchor positioning with the Popover API.

```html
<button class="trigger" popovertarget="menu">Options</button>

<div id="menu" popover class="menu">
  <button>Rename</button>
  <button>Duplicate</button>
  <button>Delete</button>
</div>
```

```css
.trigger {
  anchor-name: --menu;
}

.menu {
  position-anchor: --menu;
  position-area: bottom span-inline-start;
  position-try-fallbacks: flip-block;

  /* Reset the UA popover styles */
  margin: 0;
  border: 1px solid hsl(220 15% 85%);
  padding: 0.25rem;
  border-radius: 0.5rem;
}

.menu button {
  display: block;
  inline-size: 100%;
  text-align: start;
}
```

The `popover` attribute gives you the top layer, light dismiss on outside click and Escape, and the `popovertarget` wiring — all of which are JavaScript in a traditional component library. Anchor positioning handles the placement. Together they cover what a dropdown library does for positioning and dismissal, without a positioning library.

One detail: popovers come with user-agent styles (a margin, a border, a background, a default position of fixed and centred). Reset them, or your anchored popover will look like a default dialog box sitting slightly off.

## The arrow problem, and anchored container queries

Every tooltip implementation eventually hits this: the tooltip flipped from above to below, and now the little arrow is pointing the wrong way.

You can solve it with anchored container queries. Declare the positioned element as an anchored query container, then style based on which fallback actually won.

```css
.tooltip {
  position-anchor: --tip;
  position-area: top;
  position-try-fallbacks: flip-block;
  container-type: anchored;
}

.tooltip::before {
  content: "▲";
  position: absolute;
  inset-block-end: -0.75rem;
  inset-inline-start: 50%;
  translate: -50% 0;
}

@container anchored(fallback: flip-block) {
  .tooltip::before {
    content: "▼";
    inset-block-start: -0.75rem;
    inset-block-end: auto;
  }
}
```

`container-type: anchored` turns the positioned element into a query container that knows its own anchor-positioning state. `@container anchored(fallback: flip-block)` matches when the `flip-block` fallback is the active one.

This landed in Chrome 143. It's the kind of detail that used to be the reason people kept a JavaScript library around — "I need my arrow to flip, and CSS can't know which side it landed on." Now it can.

You can also use `@container anchored(fallback: none)` to target the default position, which is handy when the arrow styling differs by side.

## Hiding when the anchor is gone

A subtle failure mode with JavaScript-positioned tooltips: the user scrolls the trigger out of view, but the tooltip stays fixed on screen pointing at nothing.

`position-visibility` handles that declaratively.

```css
.tooltip {
  position-visibility: anchors-valid anchors-visible;
}
```

The values:

- `always` — never hide
- `anchors-valid` — hide if the anchor reference can't be resolved
- `anchors-visible` — hide if the anchor is clipped or off-screen
- `no-overflow` — hide if the positioned element would overflow its containing block

The `anchors-visible` behaviour is the one that maps to the scroll problem. It's roughly equivalent to the JavaScript check people write with `getBoundingClientRect()` on every scroll event — minus the scroll event.

## Scoping anchors to components

If you're building a component, every instance needs its own anchor name. You can't hardcode `--tooltip` and expect two tooltips on a page to work.

The usual trick is to name anchors inside a shadow root or a scoped context, but `anchor-scope` gives you a plain-CSS version:

```css
.card {
  anchor-scope: --tip;
}
```

That limits the name `--tip` to the `.card` subtree. Two cards on a page, each with an anchor named `--tip`, resolve independently. Since `anchor-scope` is Baseline since January 2026, it's safe to rely on for component libraries.

Without it, the last anchor with a given name in document order wins, and tooltips attach to the wrong thing. This is the single most likely bug you'll hit when you first put anchor positioning inside a reusable component.

## What you actually get to delete

Here are the bundle numbers for the positioning layer, measured with Bundlephobia at time of writing:

| Approach                                | Approximate gzipped size |
| --------------------------------------- | ------------------------ |
| Popper.js                               | ~7 kB                    |
| Floating UI core                        | ~8 kB                    |
| `@floating-ui/react`                    | ~31 kB                   |
| Full tooltip library (on top of either) | 10–15 kB+                |
| CSS anchor positioning                  | 0 kB of JavaScript       |

The `@floating-ui/react` figure is the one people are usually surprised by — the core is small, but the React bindings, React DOM interop, and portal handling add up quickly.

On a design system with a tooltip, a popover, a dropdown menu, and a select, that's the same positioning code bundled once but pulled in through four component dependencies. Removing it is a few kilobytes plus a meaningful amount of client-side JavaScript execution on every scroll and resize.

If bundle size is already on your radar, this pairs well with our [guide to reducing JavaScript bundle size in React](/blog/reduce-javascript-bundle-size-react). Positioning libraries are a clean win because they're pure overhead — the browser can now do the same job natively.

## What still needs JavaScript

This is the honest half of the article. Anchor positioning doesn't replace everything a positioning library does.

**Virtual anchors.** A virtual anchor is a point that isn't a DOM element — the cursor position for a right-click context menu, a coordinate on a canvas, a caret position in a rich text editor. Popper and Floating UI support this with a `virtualElement` API. CSS anchor positioning has no equivalent. You can't anchor to coordinates.

**Text selection ranges.** A "select text to see a toolbar" pattern anchors to the range's bounding rect. Still needs the Range API and a JavaScript-computed position.

**Pointer-following tooltips.** A tooltip that tracks the cursor needs a coordinate anchor. Same limitation.

**Programmatic repositioning.** There's no `element.reposition()` equivalent. The browser repositions automatically on layout changes, but if you need to force a recalculation at a specific moment, you're out of luck.

**Complex collision middleware.** `position-try-fallbacks` covers flip and `position-try-order` covers "pick the roomiest option." But a full middleware pipeline — custom offsets, size constraints, arrow alignment that adjusts independently of the box, complex shift logic — is more granular than what the declarative API expresses.

**Cross-document anchoring.** Anchors don't cross document boundaries. Not a problem for single-page apps, but worth knowing.

So the practical guidance is: **anchor positioning replaces the positioning half of a positioning library.** If you were using Floating UI for a tooltip on a button, you can delete it. If you were using it for a context menu at the cursor, you keep it — but you might keep it for one component instead of five.

## What this means for the component libraries

This is the part that will matter most over the next year, and it's worth being precise about.

The headless component libraries — Radix, React Aria, Base UI, and the newer entrants — each ship a positioning layer. For most of them that layer is JavaScript, running on scroll and resize, computing coordinates with `getBoundingClientRect()` and `ResizeObserver`. That's how a tooltip in any of those libraries works today.

As anchor positioning becomes universally available, the positioning layer in those libraries becomes optional. You'll start seeing libraries ship a CSS-first positioning path and drop the JavaScript runtime, keeping the JavaScript for the parts anchor positioning can't do (virtual anchors, focus management, dismissal state).

We covered the broader architectural shift in our [Vercel UI SDK vs Radix vs React Aria comparison](/blog/vercel-ui-sdk-vs-radix-vs-react-aria) — the "behaviors are the product, components are the shell" model. Anchor positioning pushes more of the behaviour into the browser, which makes the shell thinner. If you want to see what a fully browser-native headless component looks like, `appearance: base-select` is the other half of the same trend, and the [CSS Wrapped 2026 guide](/blog/css-wrapped-2026-features-guide) covers it alongside the rest of the year's releases.

If you're using [React Aria Components](/blog/react-aria-components), the behaviour layer it provides is still worth keeping for now — it's not only positioning. But the positioning-specific code paths are the ones most likely to be replaced first.

## Accessibility still applies

Anchor positioning changes where an element renders. It doesn't change whether assistive technology understands it.

**Tooltips need the right semantics.** `role="tooltip"` plus `aria-describedby` pointing at the tooltip's ID. Without it, a screen reader user gets nothing.

**Hover alone is not enough.** WCAG's Content on Hover or Focus criterion requires that hover or focus content is dismissible, hoverable, and persistent. A tooltip that vanishes when the user moves the pointer toward it fails. A tooltip that can't be dismissed with Escape fails. Anchor positioning doesn't fix any of that — it's a CSS problem you still have to handle.

**Show on focus.** A keyboard user navigating with Tab needs the tooltip as much as a mouse user hovering. If you're only showing on `:hover`, you've made the content unavailable to keyboard users.

**Don't put important content in a tooltip.** If it's required to complete the task, it belongs on the page. Tooltips are for supplementary information.

For the full list of criteria this touches, our [WCAG 2.2 checklist](/blog/wcag-2-2-checklist) covers Content on Hover or Focus, and our [accessibility checklist for developers](/blog/accessibility-checklist-for-developers) has the practical testing workflow.

One more: the Popover API handles Escape and light dismiss for you, which counts toward the dismissible requirement. A plain `position: absolute` div with anchor positioning does not. If you're building a hover tooltip, you're still responsible for the dismissal behaviour.

## A story about migrating a design system's tooltip

A team I worked with had a design system with four components built on Floating UI: a tooltip, a popover, a dropdown menu, and a select. All four pulled in `@floating-ui/react`.

After Firefox 162 shipped on December 8, the constraint was gone. They migrated the tooltip first — it was the simplest case, anchored to a trigger button, no virtual anchor, no programmatic control.

The tooltip component went from roughly 130 lines of React and a `useFloating()` call to about 25 lines of JSX and a stylesheet. The `@floating-ui/react` dependency stayed, because the dropdown menu and select were still using it.

Then they hit the thing that stopped the migration: the context menu. Right-click on a table row, open a menu at the cursor. That needs a virtual anchor — a coordinate, not an element. Anchor positioning can't do it. The context menu kept Floating UI.

The final state was mixed: tooltip and popover on anchor positioning, dropdown menu on anchor positioning plus the Popover API, context menu still on Floating UI for positioning. But the `@floating-ui/react` import moved from four components to one, and the shared positioning hook they'd written to wrap it got deleted entirely.

The lesson wasn't "delete the library." It was that the library got smaller in the dependency graph because it stopped being a shared concern. One component still needs it; four components used to.

## The migration checklist

If you're auditing your own positioning code:

1. **Find every element positioned with JavaScript relative to another element.** Tooltips, popovers, dropdowns, selects, date pickers, context menus.
2. **Classify each one.** Does it anchor to an element, or to a point (cursor, canvas coordinate, text range)? Element anchors can move to CSS. Point anchors can't.
3. **Check your browser support floor.** Chrome 157, Edge 157, Safari 27, Firefox 162. If your analytics show meaningful traffic below those, either keep the JavaScript path or use a polyfill for the anchor positioning API.
4. **Add `anchor-scope`** to any component that generates anchor names. Do this before you have two instances of the same component on a page.
5. **Reset popover UA styles** if you're pairing with the `popover` attribute.
6. **Set up `position-try-fallbacks`** with `flip-block` at minimum. Add `flip-inline` if the element can be near the viewport edge.
7. **Handle the arrow.** Anchored container queries, if you have an arrow that needs to flip.
8. **Add `position-visibility: anchors-visible`** if the anchor can scroll out of view.
9. **Re-test accessibility.** `role="tooltip"`, `aria-describedby`, focus trigger, Escape to dismiss.

Most of these are one line of CSS. The accessibility pass is the part that takes actual time, and it's the part that was probably already imperfect before the migration.

## Frequently asked questions

### Is CSS anchor positioning production-ready in 2026?

Yes. It became Baseline Newly Available on December 8, 2026, when Firefox 162 shipped it. Chrome 157, Edge 157, and Safari 27 already had it. Anchor positioning was an Interop 2026 focus area and the engines converged on the details during the year.

### What browsers support CSS anchor positioning?

Chrome 157+, Edge 157+, Safari 27+, Safari on iOS 27+, and Firefox 162+. The Baseline Newly Available date is December 8, 2026. Firefox shipped the core properties earlier, in version 147 in January 2026 — the December date reflects full interop convergence, not first availability.

### Can CSS anchor positioning replace Floating UI?

Partially. It replaces positioning for element-anchored elements — tooltips on buttons, dropdowns on triggers, popovers on icons. It does not replace virtual anchors (cursor position, canvas coordinates, text selection ranges), programmatic repositioning, or granular collision middleware. Many teams end up keeping Floating UI for one or two components instead of four.

### What is `position-area`?

A property that places an anchor-positioned element relative to its anchor on a 9-cell grid, with the anchor in the centre. Values like `top`, `bottom`, `left`, `right`, `center`, and the logical `block-start`, `block-end`, `inline-start`, `inline-end`. It can span cells, e.g. `position-area: bottom span-inline-end`.

### What does `position-try-fallbacks: flip-block` do?

It flips the positioned element to the opposite side on the block axis if the preferred position would overflow the viewport. `flip-inline` does the same on the inline axis. You can chain them: `position-try-fallbacks: flip-block, flip-inline`.

### How do I flip the arrow when a tooltip flips?

Use anchored container queries: set `container-type: anchored` on the positioned element, then write `@container anchored(fallback: flip-block) { ... }` to style the arrow for the flipped state. This shipped in Chrome 143.

### What is `anchor-scope` for?

Limiting which subtree an anchor name resolves in. If your component defines an anchor called `--tooltip`, two instances on the same page would otherwise collide. `anchor-scope: --tooltip` on the component root keeps each instance's anchor local. It's Baseline since January 2026.

### How do I hide an anchored tooltip when the trigger scrolls offscreen?

`position-visibility: anchors-visible`. It hides the positioned element when its anchor is clipped or off-screen. The `anchors-valid` value hides it when the anchor reference can't be resolved at all.

### Can I anchor an element to the mouse cursor?

No. Anchor positioning requires a DOM element as the anchor. Virtual anchors — cursor coordinates, canvas points, text selection ranges — still need JavaScript to compute a position.

### Do I still need the Popover API with anchor positioning?

They solve different problems. Anchor positioning handles placement. The Popover API handles the top layer, light dismiss on outside click, Escape to close, and the `popovertarget` button wiring. For dropdowns and popovers, you want both.

### Does anchor positioning work with React?

Yes. It's plain CSS, so it works in any framework. Set `anchor-name` and `position-anchor` in your stylesheet or via a CSS-in-JS solution. The one React-specific caveat is portals: the positioned element doesn't need to be a DOM descendant of the anchor, which is exactly what makes it portal-friendly.

### Does anchor positioning affect performance?

Positively, in aggregate. The browser repositions on layout changes natively, so you remove scroll listeners, `ResizeObserver` instances, and `getBoundingClientRect()` calls. On pages with long scrollable content, that's less main-thread work than the JavaScript approach. There's no observable cost to the CSS itself.

---

_Auditing a design system for JavaScript positioning code that CSS can now do natively? Red Surge Technology modernizes front-end architecture without breaking production. [Get in touch](/contact) to discuss your migration._
