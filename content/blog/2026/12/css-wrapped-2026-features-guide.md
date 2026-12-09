---
title: "CSS Wrapped 2026: The 33 New Features That Actually Matter"
date: "2026-12-09T10:00:00.000Z"
excerpt: "Chrome's CSS Wrapped 2026 highlights 33 new features across UI components, animations, layout, and productivity. Here are the ones worth adopting, with browser support and code examples."
cover_image: "/images/blog/uploads/css-wrapped-2026-features-guide.webp"
seo_title: "CSS Wrapped 2026: The 33 New CSS Features Explained"
seo_description: "CSS Wrapped 2026 covers 33 new features. Learn which ones replace JavaScript, which are production-ready, and which to wait on—with code examples and browser support notes."
author_name: "Collin Stewart"
tags:
  - CSS
  - Web Development
  - Frontend
  - Browser Features
  - JavaScript
category: "CSS"
reading_time: 16
featured: false
no_index: false
---

CSS Wrapped 2026 dropped on December 8, and the headline number is 33 features. That's up from 17 in 2024 and 22 in 2025. The pace isn't slowing down — it's accelerating.

The framing matters. Most "what's new in CSS" roundups list features alphabetically and leave you to figure out which ones matter. This one groups them by what they actually replace: the JavaScript you no longer need to write, the layout bugs you no longer need to fix, and the UI patterns you no longer need to build from scratch.

Chrome's DevRel team grouped the 33 features into five categories: **fundamental UI components**, **dynamic interactions**, **layout and typography**, **CSS productivity**, and **evolving and next-gen APIs**. Here's each category, the features worth adopting now, and the browser support reality check.

## Quick answer: which CSS Wrapped 2026 features should you use?

| Feature                               | Replaces                                    | Support                         | Adopt now?                   |
| ------------------------------------- | ------------------------------------------- | ------------------------------- | ---------------------------- |
| **`appearance: base-select`**         | Custom select components                    | Chrome 135+, Safari 27          | Yes, with fallback           |
| **Anchor positioning**                | Popper.js, Floating UI, manual tooltip math | Baseline 2026 (Firefox lagging) | Yes, progressive enhancement |
| **Scroll-driven animations**          | JS scroll listeners, IntersectionObserver   | Chrome/Edge, partial Safari     | Yes, with `@supports`        |
| **View transitions (element-scoped)** | Framer Motion page transitions              | Chrome, Safari 27               | Yes, for same-document       |
| **`contrast-color()`**                | Manual WCAG contrast calculations           | Interop 2026 focus              | Yes, with fallback           |
| **`@function`**                       | Preprocessor functions, JS helpers          | Chrome 138+, Safari 26.2        | Enhancement only             |
| **`if()`**                            | Ternary classes, `@container style()`       | Chrome 138+, Safari 26.2        | Enhancement only             |
| **`sibling-index()`**                 | `:nth-child()` rules per position           | Chrome, Safari                  | Enhancement only             |
| **`::search-text`**                   | Custom find-in-page styling                 | Chrome 157+                     | Wait for broader support     |
| **`display: grid-lanes`**             | Masonry JS libraries                        | Very new                        | Wait, or polyfill            |

The rest of this post covers each category in detail, with the code examples and the caveats.

## Category 1: Fundamental UI components

This category is the "stop building native components in JavaScript" section. Four features stand out.

### `appearance: base-select` — customizable select

For two decades, the HTML `<select>` element was effectively unstylable. You could change the border and the font, but the dropdown, the option list, and the arrow were all controlled by the operating system. Teams built custom select components in JavaScript to get control over the visual design, and then had to reimplement all the accessibility and keyboard behavior that the native select got for free.

`appearance: base-select` changes that. You opt in on the `<select>` element, and the browser gives you a fully styleable select that keeps native accessibility and keyboard handling.

```css
select,
::picker(select) {
  appearance: base-select;
}

select {
  background: #fff;
  border: 1px solid #e5e7eb;
  border-radius: 8px;
  padding: 0.5rem 1rem;
  font: inherit;
}

select::picker-icon {
  color: #6b7280;
}

option {
  padding: 0.5rem 1rem;
  background: #fff;
}

option:checked {
  background: #eff6ff;
  color: #1d4ed8;
}
```

You get a native select with custom styling, custom option rendering, and the browser still handles focus management, top-layer rendering, and screen reader announcements. It's available in Chrome 135+ and Safari 27.

**Caveat:** Firefox doesn't support `base-select` yet as of CSS Wrapped 2026. Use `@supports` to detect support and provide a fallback:

```css
@supports (appearance: base-select) {
  select {
    appearance: base-select;
  }
}
```

For most teams, this is a genuine win. Custom select components are one of the most common sources of accessibility bugs, and `base-select` eliminates them while giving you the styling control you wanted.

If you've been building accessible components with [React Aria Components](/blog/react-aria-components), `base-select` is the native equivalent. For components that still need client-side behavior, React Aria remains the right choice.

### `focusgroup` — declarative arrow-key navigation

Navigating a group of buttons or tabs with arrow keys usually requires JavaScript. You listen for `keydown`, check which key was pressed, move focus to the next sibling, wrap around at the ends. It's not complex, but it's boilerplate that gets duplicated across toolbars, tab lists, and menus.

The `focusgroup` attribute makes it declarative:

```html
<div focusgroup="toolbar">
  <button>Bold</button>
  <button>Italic</button>
  <button>Underline</button>
</div>
```

Arrow keys now move focus between the buttons, wrap at the ends, and the group behaves like a native toolbar. No JavaScript required.

This is still emerging, and the spec is being refined. If you need to support older browsers, keep your JavaScript implementation for now. But for forward-looking projects, `focusgroup` is the direction.

### Invoker commands and interest invokers

Two related features that change how popovers, dialogs, and hover cards work.

**Invoker commands** use the `commandfor` and `command` attributes to wire up button-to-target interactions without JavaScript:

```html
<button commandfor="my-dialog" command="show-modal">Open</button>
<dialog id="my-dialog">
  <p>Dialog content</p>
  <button commandfor="my-dialog" command="close">Close</button>
</dialog>
```

No `addEventListener`, no `showModal()` call. The browser wires it up.

**Interest invokers** are the hover/focus version. The `interestfor` attribute tells the browser "when the user shows interest in this element, show that target":

```html
<button interestfor="tooltip">Hover me</button>
<div id="tooltip" popover>Tooltip content</div>
```

Hovering the button shows the tooltip, moving away hides it. The `:interest-target` pseudo-class lets you style the target while interest is active.

Both features are in active development. Invoker commands have Baseline status as of late 2025; interest invokers are close but not fully shipped. If you're building menus, popovers, or tooltips, these are worth watching.

### Styling `<details>` and form validation

Two smaller but immediately useful features:

**`::details-content`** pseudo-element lets you style the content area of a `<details>` element — animate it open and closed without JavaScript:

```css
details::details-content {
  opacity: 0;
  transition:
    opacity 0.2s,
    content-visibility 0.2s allow-discrete;
}

details[open]::details-content {
  opacity: 1;
}
```

**`:user-valid` and `:user-invalid`** let you style form fields based on whether the user has interacted with them, without the "show red immediately" problem that `:invalid` has:

```css
input:user-invalid {
  border-color: #ef4444;
}
```

`user-valid` and `user-invalid` only apply after the user has interacted with the field. That's the behavior you want for validation UI.

If you're building forms, our [React controlled vs uncontrolled](/blog/react-controlled-vs-uncontrolled) guide covers the component patterns that pair with these CSS features.

## Category 2: Dynamic interactions

This is the category that replaces the most JavaScript.

### Scroll-driven animations

The `animation-timeline` property connects a CSS animation to scroll position instead of time. The animation progresses as the user scrolls, without any scroll listener or `requestAnimationFrame` loop.

```css
@keyframes fade-in {
  from {
    opacity: 0;
    transform: translateY(20px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

.card {
  animation: fade-in linear;
  animation-timeline: view();
  animation-range: entry 0% cover 40%;
}
```

The `view()` timeline tracks the element's visibility within the scrollport. The `entry 0%` to `cover 40%` range means the animation runs from the moment the element enters the viewport until it's 40% covered.

For scroll progress indicators, the `scroll()` timeline tracks the scroll position of a container:

```css
.progress-bar {
  animation: grow linear;
  animation-timeline: scroll(root);
  transform-origin: left;
}

@keyframes grow {
  from {
    transform: scaleX(0);
  }
  to {
    transform: scaleX(1);
  }
}
```

Scroll-driven animations run entirely on the compositor thread. They don't block the main thread, they don't cause layout thrash, and they don't drop frames even during heavy JavaScript execution. If you've been debugging [forced reflow or layout thrashing](/blog/layout-thrashing-vs-forced-reflow-vs-reflow), scroll-driven animations eliminate an entire category of those bugs.

**Support:** Chrome/Edge 115+, Safari 26+ partial, Firefox still behind. Use `@supports (animation-timeline: view())` to feature-detect.

### Element-scoped view transitions

The View Transition API animates between two states of the document. In 2026, you can scope the transition to a specific element instead of the whole page.

```css
.card {
  view-transition-name: card;
}

.grid-item {
  view-transition-class: card;
}
```

`view-transition-name` assigns an identity to an element. When it moves or changes, the browser animates it. `view-transition-class` lets you apply the same transition behavior to multiple elements without unique names for each.

The `::view-transition-group()` pseudo-element lets you customize the timing and easing per transition:

```css
::view-transition-group(card) {
  animation-duration: 300ms;
  animation-timing-function: cubic-bezier(0.2, 0, 0, 1);
}
```

Cross-document view transitions (multi-page apps) are also shipping, though support is more limited than same-document transitions.

**Support:** Chrome 111+, Safari 27, Firefox partial. Same-document transitions are safe to use with progressive enhancement.

### `@starting-style` and `scroll-state` queries

`@starting-style` defines the starting state for an element that's about to be inserted into the DOM, which lets you animate enter transitions without JavaScript:

```css
.toast {
  opacity: 1;
  transition: opacity 0.3s;
}

@starting-style {
  .toast {
    opacity: 0;
  }
}
```

Scroll-state container queries (`container-type: scroll-state`) let you style based on scroll position, snap state, or scrollability:

```css
.card {
  container-type: scroll-state;
}

@container scroll-state(stuck: top) {
  .card-header {
    box-shadow: 0 2px 8px rgba(0, 0, 0, 0.1);
  }
}
```

This is how you style sticky headers that change appearance when they become stuck, without an IntersectionObserver.

### Media element state pseudo-classes

Style video and audio elements based on their state:

```css
video:playing {
  border-color: #22c55e;
}
video:paused {
  border-color: #f59e0b;
}
video:muted {
  opacity: 0.8;
}
video:waiting {
  opacity: 0.5;
}
```

Five pseudo-classes: `:playing`, `:paused`, `:muted`, `:seeking`, `:buffering` (or `:waiting`). Each one maps to a native media state, and you can style it declaratively.

## Category 3: Layout and typography

This category fixes problems developers have been working around for a decade.

### Anchor positioning

Anchor positioning is the headline feature of 2026. It lets you position an element relative to another element using pure CSS, which means tooltips, dropdowns, and popovers no longer need JavaScript libraries like Floating UI or Popper.js.

```css
.trigger {
  anchor-name: --trigger;
}

.tooltip {
  position: absolute;
  position-anchor: --trigger;
  position-area: top;
  margin-bottom: 8px;
}
```

The `anchor-name` assigns a name to the anchor element. The `position-anchor` property tells the positioned element which anchor to follow. The `position-area` property specifies the preferred placement (`top`, `bottom`, `left`, `right`, and the logical variants).

Overflow handling is built in via `position-try-fallbacks`:

```css
.tooltip {
  position-anchor: --trigger;
  position-area: top;
  position-try-fallbacks: flip-block, flip-inline;
}
```

If the tooltip would overflow the top of the viewport, `flip-block` flips it to the bottom. This is the behavior that took hundreds of lines of JavaScript in Floating UI. Now it's a single property.

**Support:** Baseline 2026 (newly available since January 2026). Chrome, Edge, Safari 27 support it. Firefox is the holdout — as of September 2026, Firefox support is still limited. Use `@supports (anchor-name: --foo)` to detect.

The State of CSS 2026 report found that anchor positioning is the feature developers are avoiding the most due to browser issues, despite a 15% increase in usage. The Firefox gap is the reason. But for Chrome/Safari-only projects, it's ready today.

### `contrast-color()` and `shape()`

Two Interop 2026 focus areas.

**`contrast-color()`** picks black or white based on which has better contrast against a given color:

```css
.button {
  background: var(--brand-color);
  color: contrast-color(var(--brand-color));
}
```

No more manual WCAG contrast calculations. The browser picks the accessible option.

**`shape()`** lets you define custom shapes using CSS commands, similar to SVG paths:

```css
.blob {
  clip-path: shape(from 50% 0%, curve to 100% 50% with 60% 10%, ...);
}
```

It's an alternative to `path()` that uses CSS syntax rather than SVG syntax, which makes it easier to generate programmatically.

### `zoom`, responsive iframes, and `sibling-index()`

**`zoom`** is now a standard CSS property. Unlike `transform: scale()`, it affects layout — the element's box actually changes size. Useful for user-controlled zoom and certain responsive layouts.

**Responsive iframes** are a new `iframe` sizing model that lets you embed third-party content at a specified aspect ratio or intrinsic size, without the classic `padding-bottom` hack.

**`sibling-index()`** and **`sibling-count()`** return the element's position among its siblings and the total sibling count, as integers you can use in calculations:

```css
li {
  animation-delay: calc(sibling-index() * 60ms);
  inline-size: calc(100% / sibling-count());
}
```

This replaces a whole category of `:nth-child()` rules and JavaScript position tracking.

## Category 4: CSS productivity

This is the "CSS becomes a programming language" category, and it's the most controversial.

### `@function` — custom CSS functions

`@function` lets you define reusable functions in CSS, with parameters and return values:

```css
@function --fluid-type(--min, --max) {
  result: clamp(
    var(--min),
    var(--min) + (var(--max) - var(--min)) * (100vw - 320px) / (1280 - 320),
    var(--max)
  );
}

h1 {
  font-size: --fluid-type(1.5rem, 3rem);
}
```

Before `@function`, this required Sass or PostCSS or a JavaScript build step. Now it's native CSS.

**Support:** Chrome/Edge 138+, Safari 26.2+. No Firefox as of mid-2026. Use it as an enhancement with a static fallback.

### `if()` — conditional values

`if()` lets you conditionally choose a value inside a declaration:

```css
.button {
  background: if(
    style(--variant: primary): var(--blue-500) ;
      style(--variant: danger): var(--red-500) ; else: var(--gray-500)
  );
}
```

This replaces the "ternary class name" pattern and the container query workarounds that teams have been using for years.

**Support:** Same as `@function` — Chrome/Edge 138+, Safari 26.2+, no Firefox.

### Typed `attr()` and `random()`

**Typed `attr()`** extends the `attr()` function to work with any CSS property type, not just `content`:

```css
[data-columns] {
  grid-template-columns: repeat(attr(data-columns type(<number>)), 1fr);
}
```

**`random()`** generates a random value in a range, resolved at computed-value time:

```css
.confetti {
  translate: random(-10px, 10px) random(-10px, 10px);
}
```

Both are available in Chrome/Edge 138+ and Safari 26.2. Firefox support is pending.

## Category 5: Evolving and next-gen APIs

These are the features that change what kind of sites you can build.

### `::search-text` — styling find-in-page

The `::search-text` pseudo-element lets you style the highlighted matches when a user uses the browser's find-in-page feature:

```css
::search-text {
  background: #fef08a;
  color: #000;
}

::search-text:current {
  background: #f59e0b;
}
```

This is the first time browsers have exposed the find-in-page highlight to CSS. It's Chrome 157+ only as of late 2026, but it's a signal of where CSS is going: styling surfaces that were previously browser-controlled.

### `display: grid-lanes` — native masonry

The `masonry` value that developers have wanted for years shipped as `display: grid-lanes`:

```css
.gallery {
  display: grid-lanes;
  grid-template-columns: repeat(auto-fill, minmax(250px, 1fr));
  gap: 1rem;
}
```

Items pack into columns with varying heights, the way a Masonry JavaScript library would arrange them. No JavaScript, no absolute positioning, no measuring element heights.

**Support:** Very new. Chrome 140+ experimental, Safari partial, Firefox proposing a different syntax. Don't ship it without a fallback, but it's the future.

### `@scope` — scoped styles without naming

`@scope` lets you limit styles to a subtree without adding a class or a wrapper:

```css
@scope (.card) to (.card-footer) {
  p {
    margin: 0;
  }
}
```

Styles inside the `@scope` block only apply between the `.card` root and the `.card-footer` boundary. This is a native alternative to CSS Modules scoping and BEM naming conventions.

If you've been comparing [CSS Modules vs Tailwind](/blog/css-modules-vs-tailwind), `@scope` is the third option: native CSS scoping without a build tool or a utility framework.

## The browser support reality check

CSS Wrapped 2026 features fall into three tiers.

**Tier 1: Production-ready now.** Anchor positioning (Chrome/Safari), scroll-driven animations (Chrome/Edge, partial Safari), view transitions (same-document), `contrast-color()`, `:user-valid`/`:user-invalid`, `@starting-style`, `::details-content`, media state pseudo-classes.

**Tier 2: Enhancement-only.** `@function`, `if()`, typed `attr()`, `random()`, `sibling-index()`, `focusgroup`, `base-select`. These work in Chrome and Safari, but Firefox is a gap. Use `@supports` and provide a static fallback.

**Tier 3: Watch and wait.** `::search-text`, `display: grid-lanes`, cross-document view transitions, interest invokers. These are shipping but not broadly available.

The State of CSS 2026 survey found that browser support is still the number one pain point for CSS developers. The features are exciting, but the gap between "shipped in Chrome" and "usable in production across browsers" is real. Feature detection is not optional.

If you want to use modern CSS without breaking older browsers, the pattern is straightforward:

```css
/* Fallback first */
.card {
  box-shadow: 0 1px 3px rgba(0, 0, 0, 0.1);
}

/* Enhancement */
@supports (anchor-name: --foo) {
  .card {
    /* anchor positioning styles */
  }
}
```

This is the same progressive enhancement discipline that [CSS vendor prefixes](/blog/why-vendor-prefixes-still-exist-2026) taught us a decade ago. The features are different, but the approach is identical.

## What this means for your JavaScript

The through-line across all five categories is that CSS is absorbing work that JavaScript used to do.

Scroll animations: no more `scroll` listeners. Tooltips: no more Floating UI. Select components: no more `base-select` libraries. Page transitions: no more Framer Motion wrappers. Custom functions: no more Sass or PostCSS helpers. Scoped styles: no more BEM or CSS Modules build steps.

That's not to say JavaScript is going away. React, Vue, and Svelte still own component logic, state, and data fetching. But the styling layer is moving back toward CSS, and the JavaScript bundle gets smaller as a result.

If you've been working on [reducing your JavaScript bundle size](/blog/reduce-javascript-bundle-size-react), modern CSS is now a serious tool in that effort. Every library you replace with a native CSS feature is a few dozen kilobytes off the bundle and a few fewer bugs to debug.

## A real story: the tooltip library that became twelve lines of CSS

A team I worked with had a design system with a tooltip component. The tooltip used Floating UI for positioning, which meant a dependency, a middleware stack, and about 150 lines of React code to handle placement, flipping, and overflow.

When anchor positioning hit Baseline in January 2026, we migrated the tooltip. The new version was twelve lines of CSS and about thirty lines of JSX. The positioning logic — placement, flipping, overflow handling — moved to `position-area` and `position-try-fallbacks`.

The bundle dropped by 18KB. The component got simpler. And the tooltip actually behaved better in edge cases because the browser's overflow handling is more sophisticated than the middleware stack we'd written.

The lesson wasn't that libraries are bad. It was that the platform caught up, and the library became a layer of indirection we no longer needed. That's happening across a dozen categories right now.

## Wrapping up

CSS Wrapped 2026 is the biggest annual CSS release in years, and the feature list reflects a genuine shift. The platform is taking over responsibilities that developers have been solving with JavaScript for the better part of a decade.

The features worth adopting now are the ones that solve problems you have: anchor positioning for tooltips, scroll-driven animations for marketing pages, `base-select` for form components, `:user-invalid` for validation UI. The features to watch are `@function`, `if()`, and `grid-lanes` — they're the future, but Firefox support isn't there yet.

The rest of the list is context. It's useful to know what's coming, but you don't need to adopt it all at once. Progressive enhancement is still the right discipline, and `@supports` is still the right tool.

For the fundamentals that haven't changed, see our [CSS attribute selectors](/blog/css-attribute-selectors) guide and our [CSS Grid layout](/blog/css-grid-layout-responsive-web-design) tutorial. For how modern CSS fits into the styling decision, see our [CSS Modules vs Tailwind](/blog/css-modules-vs-tailwind) comparison and our [Tailwind v4 migration guide](/blog/tailwind-css-v4-migration-guide). For the accessibility side of these new UI components, our [WCAG 2.2 checklist](/blog/wcag-2-2-checklist) covers the requirements that `base-select` and `focusgroup` help you meet.

## Frequently asked questions

### What is CSS Wrapped 2026?

CSS Wrapped is Chrome's annual interactive showcase of the biggest CSS, HTML, and UI features shipped that year. The 2026 edition, published December 8, covers 33 features across five categories: fundamental UI components, dynamic interactions, layout and typography, CSS productivity, and evolving/next-gen APIs.

### Which CSS Wrapped 2026 features are production-ready?

Anchor positioning (Chrome/Safari), scroll-driven animations (Chrome/Edge), same-document view transitions, `contrast-color()`, `:user-valid`/`:user-invalid`, `@starting-style`, `::details-content`, and media state pseudo-classes are production-ready with progressive enhancement. `@function`, `if()`, typed `attr()`, and `sibling-index()` are enhancement-only because Firefox doesn't support them yet.

### What is anchor positioning in CSS?

A native CSS feature that lets you position an element relative to another element without JavaScript. It replaces libraries like Floating UI and Popper.js for tooltips, dropdowns, and popovers. It became Baseline newly available in January 2026 for Chrome and Safari; Firefox support is still limited.

### Does `appearance: base-select` work in Firefox?

No, not as of CSS Wrapped 2026. `base-select` is supported in Chrome 135+ and Safari 27. Firefox support is pending. Use `@supports (appearance: base-select)` to detect support and provide a fallback for Firefox.

### Can I use `@function` and `if()` in production?

As progressive enhancement only. `@function`, `if()`, typed `attr()`, `random()`, and `sibling-index()` are supported in Chrome/Edge 138+ and Safari 26.2+, but not Firefox as of mid-2026. Use them as enhancements with static fallbacks, and feature-detect with `@supports`.

### What is `display: grid-lanes`?

`display: grid-lanes` is the native CSS masonry layout that developers have wanted for years. It packs items into columns with varying heights without JavaScript or absolute positioning. It's very new — Chrome 140+ experimental — and shouldn't be shipped without a fallback yet.

### What replaced the masonry JavaScript libraries?

`display: grid-lanes` is the native CSS replacement for masonry layout libraries like Masonry.js or the CSS Grid masonry proposals. It's not broadly supported yet, but it's the direction the platform is moving. Use it as an enhancement, not a replacement, in 2026.

### What is `@scope` in CSS?

`@scope` lets you limit CSS rules to a specific subtree of the DOM without adding classes or wrapper elements. It's a native alternative to CSS Modules scoping and BEM naming. It's supported in Chrome and Safari but not Firefox as of late 2026.

### How do I know if a browser supports a CSS Wrapped 2026 feature?

Use `@supports` with a real property from the feature. For anchor positioning: `@supports (anchor-name: --foo)`. For scroll-driven animations: `@supports (animation-timeline: view())`. For `@function`: `@supports (font-size: --foo(1rem))`. Feature detection is not optional when adopting these features.

### What's the biggest CSS Wrapped 2026 feature for performance?

Scroll-driven animations, because they run on the compositor thread and eliminate the main-thread scroll listeners and `requestAnimationFrame` loops that caused jank. Anchor positioning is second, because it eliminates JavaScript positioning libraries and their layout thrashing.

---

_Need help adopting modern CSS features without breaking browser support, or auditing a codebase for JavaScript that modern CSS could replace? Red Surge Technology builds performant, maintainable frontend systems. [Get in touch](/contact) to discuss your project._
