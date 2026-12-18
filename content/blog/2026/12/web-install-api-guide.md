---
title: "The Web Install API Is On By Default: Give Your PWA a Real Install Button"
date: "2026-12-18T10:00:00.000Z"
excerpt: "Chrome and Edge 158 turned the Web Install API on by default. Here's how the install element and navigator.install() replace beforeinstallprompt, with working code and fallbacks."
cover_image: "/images/blog/uploads/web-install-api-guide.webp"
seo_title: "Web Install API: Install Buttons for PWAs That Actually Work"
seo_description: "The Web Install API is on by default in Chrome and Edge 158. Learn the install element, navigator.install(), cross-origin installs, fallbacks, and browser support."
author_name: "Collin Stewart"
tags:
  - PWA
  - Web Install API
  - JavaScript
  - Web Development
  - Frontend
category: "JavaScript"
reading_time: 14
featured: false
no_index: false
---

If you've ever built a progressive web app, you know the frustration. You ship a perfectly installable app. You write a web manifest, register a service worker, pass every Lighthouse check. And then nobody installs it.

The install prompt is a tiny icon tucked in the address bar, and most users have never noticed it exists. The one API you have to build your own button — the `beforeinstallprompt` event — is famously awkward: it fires at unpredictable times, it's browser-specific, and a lot of teams gave up on it entirely.

On December 10, 2026, Microsoft announced that the **Web Install API is now on by default in Edge and Chrome 158 and later**. This is the first time the web platform has given developers a reliable, cross-browser way to put an install button in their own interface — including a declarative HTML element that needs no JavaScript at all.

This is the guide to using it.

## Quick answer: what is the Web Install API?

The Web Install API gives you two ways to trigger a browser-controlled install flow:

- **The `<install>` element** — a declarative HTML tag the browser renders as a trusted install button. No JavaScript.
- **`navigator.install()`** — a JavaScript method you call from your own UI, for when you want full design control.

Both end in the same browser-managed install experience, and both support installing _other_ web apps, not just your own.

| Feature                 | `<install>` element    | `navigator.install()`  |
| ----------------------- | ---------------------- | ---------------------- |
| Requires JavaScript     | No                     | Yes                    |
| Browser-rendered button | Yes                    | No (you design it)     |
| Extra permission prompt | No                     | Yes                    |
| Cross-origin installs   | Yes (`installurl`)     | Yes (manifest URL)     |
| Fallback support        | Built-in content slot  | Feature detection      |
| Best for                | Simple install buttons | Custom flows, catalogs |

## The problem the API solves

Progressive web apps have been "the next big thing" for about a decade, and the reason they keep stalling is distribution. A native app gets a store page with a big Install button. A web app gets a browser affordance that most users never discover.

The Edge team said this plainly in their announcement: installing a web app isn't always obvious, users often don't realise installation is possible at all, and developers have had limited control over when and how installation is offered[reference:0].

The old answer was `beforeinstallprompt`. You listened for an event, stored it, showed your own button, then called `.prompt()` on the saved event when the user clicked. It worked, in Chromium browsers, in some situations. But the event fires on the browser's schedule, not yours. If the user has already installed the app, it never fires. If the browser decides not to fire it, you have no button and no way to know why.

The Web Install API replaces that with something you call directly. You decide when to offer installation. The browser decides whether to allow it and handles the consent flow.

## Getting started with the `<install>` element

Start here, because it's the simplest path and requires the fewest changes[reference:1].

```html
<install>
  <a href="/download">Install our app</a>
</install>
```

That's a working install button. The browser renders it with standardised text and iconography, and clicking it launches the normal installation flow. The content inside the tag is **fallback content** — it's what renders in browsers that don't support `<install>` yet, so Safari and Firefox users see a plain link instead of a broken button[reference:2].

**Installing a different app.** Point the element at another app's web manifest:

```html
<install installurl="https://otherapp.example/manifest.json">
  <a href="https://otherapp.example">Get the app</a>
</install>
```

This is the part that opens up a new distribution model. A store or directory website can trigger the installation of other web apps, so a reader can discover an app in a catalog and install it without leaving the page[reference:3]. No proprietary protocol, no platform store.

**Why the browser's button is trustworthy.** Because the browser draws the button and users can recognise it, installs triggered through `<install>` don't require a separate permission prompt[reference:4]. The user already knows what they're clicking.

## Using navigator.install() for custom UI

When you need an install prompt woven into your own interface — an onboarding step, a settings panel, a modal — you call the method directly.

```javascript
const installButton = document.querySelector("#install-app");

installButton.addEventListener("click", async () => {
  try {
    await navigator.install();
    // Installation completed, or the user was prompted for an
    // already-installed app and chose to open it.
  } catch (error) {
    if (error.name === "AbortError") {
      // The user cancelled, or the browser rejected the install.
    } else if (error.name === "DataError") {
      // The install data was invalid.
    }
  }
});
```

Microsoft's sample code catches exactly these two error names: `DataError` for invalid install data and `AbortError` when the user cancels or the browser rejects the install[reference:5].

**Cross-origin installs.** Pass a manifest URL, and optionally a manifest ID:

```javascript
await navigator.install({
  manifest: "https://app.example/manifest.json",
  manifestId: "https://app.example/home",
});
```

One important detail: the manifest URL and its `start_url` must share the same origin, and the manifest must be served over HTTPS with a JSON MIME type[reference:6]. There's also a rule about the manifest `id` — if the target manifest doesn't declare one, you have to pass the expected computed manifest ID to `navigator.install()`[reference:7]. Best practice is to declare an explicit, stable `id` in the manifest itself.

**The tradeoff.** Because you're designing the UI yourself, installs through `navigator.install()` are subject to a user permission prompt[reference:8]. That's the cost of customising.

## Browser support, honestly

This is the part that matters most for a shipping decision.

**Supported:** Edge and Chrome version 158 and later, plus other Chromium-based browsers at matching versions[reference:9]. Platforms are Windows, macOS, Linux, and ChromeOS — desktop only. The Chromium entry lists no Android, WebView, or iOS version[reference:10].

**Not supported:** WebKit's standards position is _oppose_, and Mozilla's is _no signal_[reference:11]. Plan for a fallback.

**What that means practically.** If most of your users are on Chromium desktop browsers, you can ship today. If you serve a lot of Safari or Firefox users, use the `<install>` element with a plain link inside it — it degrades to a normal link instead of breaking[reference:12].

```html
<install>
  <a href="/get-started">Get the app</a>
</install>
```

That's the whole fallback strategy. No feature detection required, though you can add it if you want to hide the button entirely on unsupported browsers:

```javascript
const supported = "install" in HTMLInstallElement.prototype;
```

## A story about the PWA nobody installed

A team I worked with built a scheduling PWA for field technicians. It worked offline, synced when connectivity returned, and had a clean mobile interface. They built a custom install button using `beforeinstallprompt`, because that's what the tutorials told them to do.

The button appeared on the dashboard, after login, in a small banner. It worked — when the event fired. But the event doesn't fire if the app is already installed, doesn't fire on some browser configurations, and doesn't fire reliably on a fresh visit. In practice the button was missing maybe 40% of the time. The team never noticed because it only showed up in development when they'd cleared their install state.

The Web Install API wouldn't have prevented that particular bug — the browser still controls the flow — but it would have made the button deterministic. You call `navigator.install()`, it either installs or throws an `AbortError`. There's no "the event didn't fire and I don't know why."

That's the real improvement. Not that the API is more powerful, but that it's predictable.

## The manifest is still your job

The API installs _from_ the manifest. A weak manifest makes a weak first impression, as the Edge team put it[reference:13]. Before you add an install button, make sure your manifest is complete:

- `name` and `short_name` — what shows in the install dialog and the app icon label
- `start_url` — where the app opens when installed
- `display: "standalone"` — so it opens in its own window
- `icons` — at least 192×192 and 512×512
- `id` — a stable, explicit identifier
- `theme_color` and `background_color` — the splash screen

A minimal, complete manifest:

```json
{
  "id": "/",
  "name": "Field Ops",
  "short_name": "Field Ops",
  "start_url": "/dashboard",
  "display": "standalone",
  "background_color": "#ffffff",
  "theme_color": "#1d4ed8",
  "icons": [
    { "src": "/icon-192.png", "sizes": "192x192", "type": "image/png" },
    { "src": "/icon-512.png", "sizes": "512x512", "type": "image/png" }
  ]
}
```

## Where to put the install button

The Edge team's guidance is straightforward: an install button _after_ a user has gotten real value from your app will land better than one on the first screen[reference:14].

The pattern that works: let the user complete a meaningful task, then offer installation as a convenience. "Install this app so it opens faster next time." Not "Install this app" before they've seen what it does.

The other thing to get right is testing the failure paths. Handle the user cancelling, and handle older browsers gracefully with the fallback content[reference:15].

## Enterprise controls

If you sell into businesses, there's a wrinkle. The existing `WebAppInstallByUserEnabled` policy can turn off user-initiated web app installs entirely, including installs started through `navigator.install()` and the `<install>` element. There's also a `web-app-installation` permissions policy that lets organisations allow or disallow the feature on origins they control[reference:16].

If you're building an internal tool, your admins may already have install policies set. Worth knowing before the support tickets arrive.

## Migrating from beforeinstallprompt

If you already have a `beforeinstallprompt` implementation, the migration is mostly deletion.

**Before:**

```javascript
let deferredPrompt;

window.addEventListener("beforeinstallprompt", (event) => {
  event.preventDefault();
  deferredPrompt = event;
  document.querySelector("#install-app").hidden = false;
});

document.querySelector("#install-app").addEventListener("click", async () => {
  if (!deferredPrompt) return;
  deferredPrompt.prompt();
  const { outcome } = await deferredPrompt.userChoice;
  deferredPrompt = null;
});
```

**After:**

```html
<install>
  <a href="/get-started">Get the app</a>
</install>
```

That's the whole thing. No event listener, no deferred prompt object, no `userChoice` handling.

If you need custom UI, the JavaScript version is still shorter than what it replaces:

```javascript
document.querySelector("#install-app").addEventListener("click", async () => {
  try {
    await navigator.install();
  } catch (error) {
    // AbortError: cancelled. DataError: invalid install data.
  }
});
```

The `beforeinstallprompt` event still exists and still works in Chromium browsers, but the Web Install API is the better path for new work.

## Frequently asked questions

### Is the Web Install API available in all browsers?

No. It's available in Chrome and Edge 158 and later, plus other Chromium-based browsers at matching versions. WebKit's standards position is _oppose_ and Mozilla's is _no signal_, so Safari and Firefox aren't supported. Use the `<install>` element's fallback content for those browsers.

### What's the difference between `<install>` and `navigator.install()`?

The `<install>` element is declarative HTML — the browser renders a trusted button, and no JavaScript is required. `navigator.install()` is an imperative JavaScript API that lets you design your own UI, at the cost of a user permission prompt.

### Can I install a different web app from my site?

Yes. Use the `installurl` attribute on the `<install>` element, or pass a manifest URL to `navigator.install()`. The manifest URL and its `start_url` must share the same origin, and the manifest must be served over HTTPS with a JSON MIME type.

### Does the Web Install API work on mobile?

Not as of Chrome 158. The Chromium entry lists desktop only — no Android, WebView, or iOS version. Mobile installation still uses the existing browser affordances.

### What happens in browsers that don't support it?

The `<install>` element renders its fallback content — whatever you put inside the tag. That's why the recommended pattern is a simple link inside the element.

### Do I need a web manifest?

Yes. The API installs from the manifest, so you need a complete one: `name`, `start_url`, `display: "standalone"`, icons, and an explicit `id`. A manifest that doesn't declare an `id` requires you to pass the computed manifest ID to `navigator.install()`.

### How do I handle the user cancelling the install?

Catch the promise rejection and check for `AbortError`. That error name covers both a user cancel and a browser rejection of the install.

### Does this replace beforeinstallprompt?

For new code, yes. `beforeinstallprompt` still works in Chromium browsers, but the Web Install API is deterministic and doesn't depend on an event firing on the browser's schedule.

### Can I hide the install button on unsupported browsers?

Yes. Check for support before showing your custom UI — for example, by feature-detecting the `install` method on `navigator`. The `<install>` element's fallback content handles this automatically.

### Does an enterprise policy affect this?

Yes. The `WebAppInstallByUserEnabled` policy can disable user-initiated installs entirely, and a `web-app-installation` permissions policy lets organisations control it on origins they own. If you're building internal tools, check with IT before shipping.

---

_A PWA that nobody installs isn't a distribution problem — it's a discoverability problem. Red Surge Technology helps teams build installable web apps that actually get used. [Get in touch](/contact) to discuss your project._
