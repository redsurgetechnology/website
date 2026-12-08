---
title: "Next.js 16 Cache Components & Partial Prerendering: The Complete Guide"
date: "2026-12-08T10:00:00.000Z"
excerpt: "Next.js 16 flipped caching from implicit to explicit. Here's how Cache Components, 'use cache', and Partial Prerendering work together—and what breaks when you migrate from 15."
cover_image: "/images/blog/uploads/nextjs-16-cache-components-ppr-guide.webp"
seo_title: "Next.js 16 Cache Components & Partial Prerendering: Complete Guide"
seo_description: "Next.js 16 replaces implicit caching with the 'use cache' directive and partial prerendering. Learn PPR, cacheLife, cacheTag, and the migration from Next.js 15."
author_name: "Collin Stewart"
tags:
  - Next.js
  - React
  - Performance
  - Caching
  - Web Development
category: "Web Development"
reading_time: 16
featured: false
no_index: false
---

Next.js 16 is the release where caching stopped being something the framework did to you and became something you do deliberately.

In Next.js 15 and earlier, caching was implicit. `fetch` calls were cached by default. Route segments had `revalidate` exports. The whole model was built around the idea that the framework would cache things unless you opted out. That model was convenient until it wasn't — teams routinely shipped bugs where data wasn't updating because a `fetch` was cached longer than anyone expected.

Next.js 16 replaces that with **Cache Components**, a model where nothing is cached unless you explicitly mark it with `'use cache'`. The framework then composes your cached components into a static shell, streams in the dynamic parts, and gives you fine-grained control over exactly what gets cached, for how long, and when it gets invalidated.

That composition is **Partial Prerendering (PPR)**. It's the reason the caching model changed: PPR requires knowing explicitly which parts of a route are static and which are dynamic, so implicit caching had to go.

This guide covers how the new model works, how `'use cache'`, `cacheLife`, and `cacheTag` fit together, what PPR actually renders, and the migration path from Next.js 15. If you're still deciding between ISR and SSR, our [ISR vs SSR comparison](/blog/nextjs-isr-vs-ssr) covers the older model. This post is about the model that replaces it.

## Quick answer: what changed in Next.js 16?

| What                      | Next.js 15                             | Next.js 16                                   |
| ------------------------- | -------------------------------------- | -------------------------------------------- |
| **Caching default**       | Implicit (cached unless opted out)     | Explicit (nothing cached unless opted in)    |
| **Caching mechanism**     | `fetch` cache, `revalidate` export     | `'use cache'` directive                      |
| **Revalidation**          | `revalidate` route segment config      | `cacheLife()` for TTL, `cacheTag()` for tags |
| **Route segment configs** | `dynamic`, `revalidate`, `fetchCache`  | Replaced by `use cache` + `cacheLife`        |
| **Partial Prerendering**  | Experimental flag (`experimental.ppr`) | Built into Cache Components                  |
| **Bundler**               | Webpack default                        | Turbopack default                            |
| **Middleware**            | `middleware.ts`                        | `proxy.ts`                                   |
| **Request APIs**          | Sync with warning                      | Async required                               |

**The one-sentence version:** Next.js 16 makes caching explicit, and Partial Prerendering composes explicit caching into a single route that ships a static shell immediately and streams dynamic content as it resolves.

## How Cache Components actually work

Enable them in `next.config.ts`:

```typescript
// next.config.ts
import type { NextConfig } from "next";

const nextConfig: NextConfig = {
  cacheComponents: true,
};

export default nextConfig;
```

Once enabled, the mental model shifts. A component without `'use cache'` is dynamic — it renders on every request. A component _with_ `'use cache'` is cached, and its output becomes part of the static shell.

```tsx
// app/products/page.tsx
async function Products() {
  "use cache";
  const products = await db.product.findMany();
  return <ProductGrid products={products} />;
}

export default async function Page() {
  return (
    <main>
      <h1>Products</h1>
      <Products />
    </main>
  );
}
```

At build time, Next.js renders `<Products />` once and bakes its HTML into the static shell. The page ships with the products already visible. No client-side fetch, no loading spinner, no hydration step to populate the grid.

That's the core idea. `'use cache'` is essentially a component-level version of the `Cache-Control` HTTP header. It tells Next.js: "this output is cacheable, treat it as static."

## The static shell and the dynamic holes

Partial Prerendering is what happens when you mix cached and dynamic content in the same route. The cached parts become the **static shell**. The dynamic parts become **dynamic holes**, wrapped in `<Suspense>`.

```tsx
import { Suspense } from "react";
import { cookies } from "next/headers";

async function BlogPosts() {
  "use cache";
  const posts = await db.post.findMany();
  return <PostList posts={posts} />;
}

async function UserAvatar() {
  const session = (await cookies()).get("session")?.value;
  const user = await getUser(session);
  return <Avatar user={user} />;
}

export default function Page() {
  return (
    <main>
      <Suspense fallback={<AvatarSkeleton />}>
        <UserAvatar />
      </Suspense>
      <BlogPosts />
    </main>
  );
}
```

Here's what Next.js does with that page:

1. **At build time**, it renders `<BlogPosts />` because it's cached. Its HTML goes into the static shell.
2. **It skips rendering `<UserAvatar />`** because it reads cookies — it's dynamic. Instead, it leaves a placeholder in the shell.
3. **The static shell ships immediately** to the browser. The blog posts are visible, the avatar area shows the fallback.
4. **`<UserAvatar />` renders per request** and streams into the placeholder.

The result: one HTTP response that contains a fully-rendered static page _and_ streams in the personalized content. The user sees content immediately and the personalized part fills in a moment later.

This is the thing PPR was designed for. Before Next.js 16, you had to choose between a fully static page (fast, but no personalization) or a fully dynamic page (personalized, but slow). PPR gives you both in a single route.

## cacheLife and cacheTag: controlling what gets cached and for how long

`'use cache'` alone caches indefinitely. That's fine for data that never changes, but most data has a shelf life. `cacheLife()` and `cacheTag()` are how you control it.

### cacheLife: TTL profiles

`cacheLife()` sets how long a cached component stays fresh. It accepts named profiles or an explicit configuration.

```tsx
import { cacheLife } from "next/cache";

async function Metrics() {
  "use cache";
  cacheLife("minutes");
  const metrics = await db.metrics.findMany();
  return <MetricsGrid metrics={metrics} />;
}
```

The named profiles are:

| Profile   | Stale | Revalidate | Expire |
| --------- | ----- | ---------- | ------ |
| `seconds` | 0s    | 1s         | 60s    |
| `minutes` | 5m    | 1m         | 1h     |
| `hours`   | 5m    | 1h         | 1d     |
| `days`    | 5m    | 1d         | 1w     |
| `weeks`   | 5m    | 1w         | 1mo    |
| `max`     | 5m    | 30d        | 1y     |

You can also pass an explicit configuration if the named profiles don't fit:

```tsx
cacheLife({
  stale: 300, // serve stale for 5 min
  revalidate: 60, // revalidate every 60s
  expire: 3600, // hard expire after 1h
});
```

The `stale` value is what enables stale-while-revalidate behavior. Between `revalidate` and `expire`, the cached version is served while a background regeneration happens.

### cacheTag: on-demand invalidation

`cacheTag()` attaches a tag to a cached component so you can invalidate it explicitly later. This is how you wire up CMS webhooks and other on-demand revalidation.

```tsx
import { cacheTag } from "next/cache";

async function BlogPost({ slug }: { slug: string }) {
  "use cache";
  cacheTag(`post:${slug}`);
  const post = await db.post.findUnique({ where: { slug } });
  return <Article post={post} />;
}
```

Then in a webhook handler or API route:

```tsx
// app/api/webhooks/cms/route.ts
import { revalidateTag } from "next/cache";

export async function POST(request: Request) {
  const { slug } = await request.json();
  revalidateTag(`post:${slug}`);
  return Response.json({ revalidated: true });
}
```

When the CMS publishes an update, it hits the webhook, `revalidateTag` invalidates the cached component, and the next request renders fresh content into the shell. Users see the updated post immediately.

This is the same pattern as the old `revalidateTag` from ISR, but now it works per-component rather than per-route. You can have three cached components on the same page with three different tags, and invalidate one without touching the others.

If you've set up a CMS integration before, our [Next.js CMS integration guide](/blog/nextjs-cms-integration-guide) covers the webhook plumbing. The change in Next.js 16 is that the tag now attaches to a component instead of a fetch call.

## What PPR actually looks like in the browser

The behavioral difference between PPR and traditional SSR is subtle but meaningful.

**Traditional SSR:** The server renders the full page, waits for all data to resolve, then sends HTML. If the slowest component takes 800ms, the user sees nothing for 800ms.

**Traditional static:** The page is prerendered at build time and served as-is. Fast, but no personalization and stale until the next build.

**PPR:** The server sends the static shell immediately (containing all cached components), then streams dynamic components as they resolve. The user sees content in ~50ms, and personalized parts fill in over the next few hundred milliseconds.

The browser gets one HTTP response with a stable `Content-Length` for the static shell, followed by streamed chunks for the dynamic holes. From the user's perspective, the page appears instantly with a loading state in the dynamic regions.

## A real story: the dashboard that got 300ms back

A team I worked with had a dashboard that was SSR-rendered. The page included three sections: a cached product catalog (rarely changed), a metrics panel (updated every few minutes), and a user-specific greeting (fetched per request).

Under Next.js 15, the whole page was SSR. The static product catalog re-rendered on every request, the metrics panel re-fetched on every request, and the user greeting re-fetched on every request. First byte took around **420ms** because the slowest of the three determined when the response started.

We migrated the page to Next.js 16 Cache Components. The product catalog got `'use cache'` with `cacheLife('hours')`. The metrics panel got `'use cache'` with `cacheLife('minutes')` and a `cacheTag('metrics')` for webhook invalidation. The user greeting stayed dynamic inside a `<Suspense>` boundary.

First byte dropped to **~85ms** because the static shell shipped immediately. The user greeting streamed in over the next 200ms. The metrics and catalog never appeared to load at all — they were in the shell.

The interesting part was what changed _operationally_. The team no longer had to think about "should this page be SSR or ISR?" They thought about each component individually: "is this data cacheable, and for how long?" That's a more granular mental model, and it led to better decisions.

The lesson: PPR doesn't just improve performance. It changes the unit of caching from the route to the component, which is where the real caching decisions live anyway.

## Migration from Next.js 15

The upgrade is more involved than a minor version bump. Next.js 16 has six major breaking changes, and the caching model is the biggest.

### Step 1: Upgrade to Next.js 16 first

Don't enable `cacheComponents` until you're on 16 and the app builds. Next.js 16 requires Node 20.9+ and TypeScript 5.1+. Fix the non-caching breaking changes first:

- **Async request APIs.** `params`, `searchParams`, `cookies()`, and `headers()` must be awaited. This was a warning in 15; it's required in 16.
- **Middleware → proxy.** The `middleware.ts` convention is replaced by `proxy.ts`. There's a codemod for this.
- **Parallel routes require `default.js`.** If you use `@slot` parallel routes, each one needs an explicit `default.js`.
- **`next lint` removed.** Use ESLint directly.
- **Async image params.** `generateImageMetadata` and the image generation function now receive `params` as a Promise.

Run the official codemod:

```bash
npx @next/codemod@canary upgrade latest
```

### Step 2: Enable cacheComponents

```typescript
// next.config.ts
const nextConfig = {
  cacheComponents: true,
};
```

At this point, the build will surface everything that was relying on implicit caching. That's the migration work.

### Step 3: Convert route segment configs

If you had `export const revalidate = 3600` at the top of a page, that's now handled by `cacheLife()` on the components that need it.

```tsx
// Next.js 15 — route-level revalidation
export const revalidate = 3600;

export default async function Page() {
  const data = await fetchData();
  return <View data={data} />;
}
```

```tsx
// Next.js 16 — component-level caching
import { cacheLife } from "next/cache";

async function CachedData() {
  "use cache";
  cacheLife("hours");
  const data = await fetchData();
  return <View data={data} />;
}

export default async function Page() {
  return <CachedData />;
}
```

The `dynamic` and `fetchCache` configs are similarly replaced. Remove them, then add `'use cache'` to the components that should be static.

### Step 4: Migrate revalidateTag calls

If you were calling `revalidateTag(tag)` from webhooks, the API changed. In Next.js 16 it requires a second argument — a cache lifecycle profile:

```tsx
// Next.js 15
revalidateTag("posts");

// Next.js 16
revalidateTag("posts", "max");
```

The profile determines how the invalidation interacts with any in-flight prefetches. `'max'` is the safest default for most cases.

### Step 5: Wrap dynamic content in Suspense

Once `cacheComponents` is enabled, any component that reads request-time APIs (`cookies()`, `headers()`, `searchParams`) and isn't wrapped in `<Suspense>` will cause a build error. This is PPR enforcing the static-shell model.

The fix is to wrap the dynamic component:

```tsx
<Suspense fallback={<Skeleton />}>
  <DynamicComponent />
</Suspense>
```

The build error message tells you exactly which component is missing the boundary. Work through them one at a time.

## Common migration mistakes

**Caching too much.** The most common mistake is adding `'use cache'` to everything that was previously implicitly cached. Not everything should be cached — user-specific data, real-time metrics, and authenticated content should stay dynamic. Think about each component individually.

**Forgetting that `cookies()` makes a component dynamic.** If a component reads cookies, it can't be cached. That's not a bug; it's the point. Wrap it in `<Suspense>` and let it stream.

**Setting `cacheLife('max')` on data that changes.** `'max'` means the cache only invalidates via explicit `revalidateTag` calls. If you don't wire up a webhook, the data goes stale for up to 30 days. Use named profiles like `'minutes'` or `'hours'` for data with a natural refresh cadence.

**Not using cache tags.** If you use `cacheLife` but not `cacheTag`, you have TTL-based caching with no way to invalidate on demand. That's fine for some data, but for CMS content you almost always want tag-based invalidation.

**Migrating the whole app at once.** `cacheComponents` is a config flag, but you can enable it incrementally by running the build, seeing what breaks, and migrating one route at a time. Don't try to convert every page in one PR.

## How this relates to ISR

If you've been using ISR, the mental model shifts but the underlying goal is the same: serve static content fast, update it when it changes.

| ISR (Next.js 15)                  | Cache Components (Next.js 16)          |
| --------------------------------- | -------------------------------------- |
| Route-level caching               | Component-level caching                |
| `export const revalidate = 3600`  | `cacheLife('hours')` on a component    |
| `revalidatePath('/posts/[slug]')` | `cacheTag('post:slug')` on a component |
| `revalidateTag('posts')`          | `revalidateTag('posts', 'max')`        |
| Page either static or dynamic     | Page is static shell + dynamic holes   |

The big conceptual change: ISR caches whole pages. Cache Components caches components. That's a finer granularity, which means a page can have some cached sections and some dynamic sections without splitting it into multiple routes.

If you're still reasoning about ISR, our [complete ISR guide](/blog/nextjs-isr-guide) covers the Next.js 15 model. The [ISR vs SSR comparison](/blog/nextjs-isr-vs-ssr) covers when each was the right choice. Both are worth reading before migrating, because the concepts map cleanly to the new model.

## When to migrate and when to wait

**Migrate if:**

- You're already on Next.js 15 and the async request APIs are already done.
- You have pages that mix static and personalized content — PPR is genuinely a win for these.
- You want finer-grained control over what gets cached and invalidated.
- You're starting a new Next.js project (16 is the default now).

**Wait if:**

- You're on Next.js 14 or earlier — do a two-step upgrade through 15 first.
- Your app depends on middleware heavily and the proxy migration is non-trivial for your setup.
- You have a release coming up and can't absorb the migration risk.

The migration isn't a weekend project for a large app. Budget a week for a mid-sized application, more for a monorepo. The good news is that it's mostly mechanical — the build errors tell you exactly what needs to change.

## A note on Turbopack

Next.js 16 makes Turbopack the default bundler for both development and production. The performance gains are real — **2–5x faster production builds** and **up to 10x faster Fast Refresh** — and require no configuration.

If you have a custom Webpack setup, you can keep using it:

```bash
next dev --webpack
next build --webpack
```

But for most teams, the zero-config default is worth adopting. The only reason to stay on Webpack is if a specific plugin you depend on hasn't been ported to Turbopack yet.

## Wrapping up

Next.js 16's caching model is a bigger conceptual change than it looks. Moving from implicit to explicit caching shifts the question from "should this page be static or dynamic?" to "should this component be cached, and for how long?" That's a more granular question, and it leads to better architecture.

Partial Prerendering is the payoff. It lets a single route ship a static shell immediately and stream dynamic content, which means you no longer have to choose between fast and personalized. The static shell arrives in tens of milliseconds; the dynamic holes fill in as they resolve.

The migration is a week of mechanical work for most apps. The build errors guide you. The result is a faster app and a clearer mental model.

For the background on the rendering strategies this replaces, see our [ISR vs SSR comparison](/blog/nextjs-isr-vs-ssr), our [complete ISR guide](/blog/nextjs-isr-guide), and our [RSC architecture explainer](/blog/what-is-the-nextjs-server-rsc-architecture). For the CMS webhook side of cache tags, our [Next.js CMS integration guide](/blog/nextjs-cms-integration-guide) covers the plumbing.

## Frequently asked questions

### What are Cache Components in Next.js 16?

Cache Components are a set of features that let you mark specific parts of your component tree as cacheable using the `'use cache'` directive. When enabled via `cacheComponents: true` in `next.config.ts`, caching becomes explicit — nothing is cached unless you opt in.

### What is Partial Prerendering in Next.js 16?

Partial Prerendering (PPR) lets a single route ship a static shell prerendered at build time, with dynamic holes wrapped in `<Suspense>` that stream in per request. It's built into the Cache Components model and is enabled automatically when you turn on `cacheComponents`.

### What's the difference between Next.js 15 and 16 caching?

Next.js 15 used implicit caching — `fetch` calls were cached by default, route segments had `revalidate` exports. Next.js 16 uses explicit caching — nothing is cached unless you add `'use cache'`. The shift was necessary to make PPR work, because PPR requires knowing which parts of a route are static and which are dynamic.

### How do I migrate from Next.js 15 to 16?

Upgrade to 16 first and fix the non-caching breaking changes (async request APIs, middleware → proxy, parallel route defaults). Then enable `cacheComponents: true` in `next.config.ts`. The build will surface everything that was relying on implicit caching. Convert route segment configs to `'use cache'` with `cacheLife()`, and update `revalidateTag` calls to include a cache lifecycle profile as the second argument.

### What does 'use cache' actually do?

`'use cache'` marks a component or function as cacheable. At build time (or on first request), Next.js renders the component once and bakes its output into the static shell. Subsequent requests serve the cached version until it's invalidated or expires via `cacheLife`.

### What's the difference between cacheLife and cacheTag?

`cacheLife()` sets how long a cached component stays fresh — it's the TTL. `cacheTag()` attaches a tag so you can invalidate the cache explicitly later with `revalidateTag`. Use `cacheLife` for time-based expiry and `cacheTag` for on-demand invalidation from webhooks.

### Why does my build fail with "missing Suspense boundary"?

When `cacheComponents` is enabled, any component that reads request-time APIs (`cookies()`, `headers()`, `searchParams`) must be wrapped in `<Suspense>`. That's PPR enforcing the static-shell model — dynamic content has to be streamable. The build error tells you which component needs the boundary.

### Is Turbopack required in Next.js 16?

Turbopack is the default bundler for both development and production in Next.js 16, but it's not required. You can opt out with `--webpack` on `next dev` and `next build` if you have a custom Webpack setup. The only reason to stay on Webpack is if a plugin you depend on hasn't been ported yet.

### Should I migrate to Next.js 16 now or wait?

Migrate now if you're already on 15 with async request APIs and you have pages mixing static and personalized content — PPR is a real win for those. Wait if you're on 14 or earlier (do a two-step upgrade first), or if your middleware setup makes the proxy migration non-trivial.

### Does Cache Components replace ISR?

Conceptually yes, mechanically no. ISR cached whole routes; Cache Components cache individual components. The goal is the same — serve static content fast and update it when it changes — but the granularity is finer. `cacheTag` and `revalidateTag` replace `revalidatePath` and route-level `revalidate`.

---

_Need help migrating a Next.js app to Cache Components without breaking your build, or architecting PPR for a dashboard that mixes static and personalized content? Red Surge Technology builds modern Next.js architectures. [Get in touch](/contact) to discuss your migration._
