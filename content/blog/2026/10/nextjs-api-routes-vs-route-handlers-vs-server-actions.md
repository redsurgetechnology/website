---
title: "Next.js vs REST API: Should You Build a Separate Backend?"
date: "2026-10-08T10:00:00.000Z"
excerpt: "Should you use Next.js built-in API routes or build a separate REST API? A decision framework for that question, plus the comparison of Route Handlers vs Server Actions once you've chosen Next.js."
cover_image: "/images/blog/uploads/nextjs-api-routes-vs-route-handlers-vs-server-actions.webp"
seo_title: "Next.js vs REST API: Built-in Routes or Separate Backend?"
seo_description: "Next.js built-in API routes vs a separate REST API backend. Learn when each makes sense, how Route Handlers and Server Actions fit in, and where GitHub Actions doesn't belong."
author_name: "Collin Stewart"
last_modified: "2026-12-01T10:00:00.000Z"
tags:
  - Next.js
  - API
  - Server Actions
  - Web Development
  - JavaScript
category: "JavaScript"
reading_time: 15
featured: false
no_index: false
---

If you've searched **"next.js vs rest api"** or **"rest api vs next.js"**, you're asking a bigger question than "which Next.js pattern should I use?" You're asking whether Next.js should be your API layer at all, or whether you need a separate backend.

That's the question this page answers first. Then it covers the Next.js-specific patterns — API Routes, Route Handlers, and Server Actions — for when you've decided to keep the backend inside Next.js.

## Next.js vs REST API: the decision

There are three options for your API layer. Each makes sense for different teams.

**Option 1: Next.js built-in routes** (API Routes or Route Handlers)
One codebase, one deployment, shared TypeScript types between client and server.

**Option 2: A separate REST API** (Express, Fastify, NestJS, Django, Laravel, Go)
Two codebases, two deployments, but independent scaling and language choices.

**Option 3: A BaaS platform** (Supabase, Firebase)
No custom API code. Clients talk directly to the database with row-level security.

### Quick decision table

| Question                                                     | If yes →              |
| ------------------------------------------------------------ | --------------------- |
| Is your API primarily for your own frontend?                 | **Next.js routes**    |
| Is your team small and JS/TS-based?                          | **Next.js routes**    |
| Do you need to share TypeScript types client-to-server?      | **Next.js routes**    |
| Do you serve multiple clients (iOS, Android, third parties)? | **Separate REST API** |
| Do you need independent API scaling?                         | **Separate REST API** |
| Do you need a non-JavaScript backend?                        | **Separate REST API** |
| Is your data model simple and mostly CRUD?                   | **BaaS platform**     |

### Use Next.js built-in routes when:

- Your API is primarily for your own frontend
- Your team is small enough to benefit from a single codebase
- You don't need independent scaling for the API
- You want to share TypeScript types between client and server
- You're already deploying on Vercel or a similar platform

### Use a separate REST API when:

- Your API serves multiple clients (web, iOS, Android, third-party integrations)
- You need to scale the API independently from the frontend
- You have a team that specializes in backend (Node, Python, Go, Rust)
- You need a language other than JavaScript for the backend
- You need to deploy the API on infrastructure that Next.js can't run on

### Use a BaaS (Supabase, Firebase) when:

- Your data model is simple enough for a direct client-to-database connection
- You want to avoid writing API code entirely
- Row-level security (Supabase) or Security Rules (Firebase) are sufficient for authorization
- You don't need complex business logic on the server

The most common mistake I see is teams building a separate REST API when Next.js routes would have been fine. The second most common is building everything in Next.js when a separate backend would have been the right call. If you want to compare those platforms in detail, see our [Supabase vs Firebase](/blog/supabase-vs-firebase) guide.

### What a separate REST API actually looks like

If you go the separate-API route, the shape of the project is different from Next.js:

```
my-app/
├── apps/
│   ├── web/          # Next.js frontend
│   └── api/          # Express/Fastify/NestJS backend
├── packages/
│   └── shared-types/ # TypeScript types shared between them
```

You deploy the two separately. The frontend fetches from `https://api.yourapp.com/v1/*`. You need CORS configuration, separate authentication (usually JWTs), and a shared types package so the frontend knows what the API returns. It's more infrastructure but gives you independent scaling and the freedom to swap either side.

## If you're staying on Next.js: which pattern?

Once you've decided Next.js is your API layer, you have three patterns. Here's the quick answer.

| Question                                                                 | If yes →          |
| ------------------------------------------------------------------------ | ----------------- |
| Do external clients (mobile, third parties, webhooks) need to call this? | **Route Handler** |
| Do you need caching, custom HTTP methods, or streaming?                  | **Route Handler** |
| Is this a form submission or mutation from your own UI?                  | **Server Action** |
| Are you on the Pages Router and it's working?                            | **API Route**     |

The rule most teams land on: **Route Handlers for anything that looks like an API. Server Actions for anything that looks like a form.**

### API Routes (Pages Router)

The original Next.js API pattern. Files in `pages/api/*.ts` become endpoints. Each file exports a single default handler that receives Node's `req` and `res`.

```javascript
// pages/api/users.js
export default function handler(req, res) {
  if (req.method === "GET") {
    res.status(200).json({ users: [] });
  } else {
    res.status(405).json({ error: "Method not allowed" });
  }
}
```

**Status:** Legacy. Still works, won't get new features. Pages Router only.

**When to use:** You're maintaining a Pages Router project and it's working.

### Route Handlers (App Router)

The App Router equivalent. Files in `app/api/*/route.ts` export named functions per HTTP method, using Web Platform `Request` and `Response`.

```javascript
// app/api/users/route.ts
export async function GET() {
  return Response.json({ users: [] });
}

export async function POST(request) {
  const body = await request.json();
  return Response.json({ created: true }, { status: 201 });
}
```

**Status:** Current. Recommended for all new projects.

**When to use:** You need a real HTTP endpoint — webhooks, public APIs, streaming responses, anything external clients need to call.

A canonical Route Handler for a Stripe webhook:

```javascript
// app/api/webhooks/stripe/route.ts
export async function POST(request) {
  const signature = request.headers.get("stripe-signature");
  const event = await verifyStripeWebhook(request, signature);

  if (event.type === "payment_intent.succeeded") {
    await fulfillOrder(event.data);
  }

  return Response.json({ received: true });
}
```

### Server Actions

Not API routes at all. Functions marked with `'use server'` that run on the server and are called directly from React components.

```javascript
// app/actions.ts
"use server";

export async function createUser(formData) {
  const name = formData.get("name");
  await db.users.create({ data: { name } });
  revalidatePath("/users");
}
```

```jsx
// app/components/UserForm.tsx
"use client";
import { createUser } from "./actions";

export function UserForm() {
  return (
    <form action={createUser}>
      <input name="name" required />
      <button type="submit">Create</button>
    </form>
  );
}
```

**Status:** Current. Recommended for mutations from your own UI.

**When to use:** Form submissions, button-triggered mutations, optimistic updates.

## The full pattern comparison

| Dimension                   | API Routes (Pages)    | Route Handlers (App)           | Server Actions               |
| --------------------------- | --------------------- | ------------------------------ | ---------------------------- |
| **Location**                | `pages/api/*.ts`      | `app/api/*/route.ts`           | Anywhere with `'use server'` |
| **API Style**               | Node.js `req`/`res`   | Web `Request`/`Response`       | Function call                |
| **HTTP Methods**            | Single default export | Named per method               | POST only                    |
| **External Access**         | Yes                   | Yes                            | No                           |
| **Caching**                 | Manual                | GET can be cached              | Not cacheable                |
| **Progressive Enhancement** | No                    | No                             | Yes (works without JS)       |
| **Best For**                | Legacy Pages Router   | REST APIs, webhooks, streaming | Forms, mutations             |

The row that drives most decisions is **External Access**. Route Handlers expose a URL any client can call. Server Actions don't. That single difference drives 90% of the decision-making.

## Progressive enhancement: Server Actions work without JS

A form using `<form action={serverAction}>` submits via standard HTTP POST if JavaScript fails to load. The action still runs.

Route Handlers and API Routes require client-side JavaScript. If JS fails, the form does nothing.

This matters for accessibility, unreliable networks, and older devices. It's free, and most teams don't think about it until they need it.

## Common mistakes

**Using Server Actions for data fetching.** Server Actions are always POST and never cached. Use Server Components for reads and Route Handlers for cached GETs.

**Using API Routes on the App Router.** API Routes only work in Pages Router. Use Route Handlers.

**Trying to call Server Actions from a mobile app.** Server Actions don't expose a stable public URL. External clients need Route Handlers — or, if you're serving mobile apps plus web, consider a separate REST API entirely.

**Forgetting to revalidate after mutations.** Server Actions don't automatically invalidate cached pages. Call `revalidatePath` or `revalidateTag`.

**Building a separate REST API for a single Next.js frontend.** You're paying for infrastructure and deployment complexity you don't need. Start with Next.js routes; extract later if you have a reason.

**Not validating input in Server Actions.** Server Actions receive `FormData` from the client. Never trust it. Validate everything server-side with Zod or Valibot.

## A real story: rewriting an API-first form with Server Actions

A few months ago, I worked on a Next.js app built with the Pages Router. Every form submission followed the same pattern: client-side fetch to an API Route, a handler that validated and saved the data, and a client-side state update to show the result. Each form had a custom loading hook, each API Route had manual request parsing.

We migrated to the App Router and replaced the API Routes with Server Actions. A form that had been 120 lines across two files became 40 lines in one. Loading state was handled by `useFormStatus`. Error handling was the action's return value. Optimistic updates came free with `useOptimistic`.

The part that surprised me most: progressive enhancement worked out of the box. With the old API Route approach, if JavaScript failed to load, the form did nothing. With Server Actions, the form submitted and the action ran.

We didn't eliminate Route Handlers entirely. The Stripe webhook stayed a Route Handler. The public API for our mobile app stayed Route Handlers. But the internal mutations moved to Server Actions. The codebase got smaller.

## Frequently asked questions

### Should I use Next.js or a separate REST API?

Use Next.js built-in routes when your API is primarily for your own frontend, your team is small, and you don't need independent scaling. Use a separate REST API when your API serves multiple clients (iOS, Android, third parties), when you need independent scaling, or when you need a non-JavaScript backend.

### Can I use Next.js as a REST API?

Yes. Next.js Route Handlers (App Router) and API Routes (Pages Router) can serve standard REST endpoints over HTTP. Many teams use Next.js as their entire backend.

### What's the difference between Next.js API Routes and a REST API?

"Next.js API Routes" is a specific pattern for defining API endpoints inside a Next.js project. "REST API" is a general architectural style. You can build a REST API _using_ Next.js API Routes, or you can build one in Express, Fastify, NestJS, Django, or Laravel.

### When should I use a separate REST API instead of Next.js?

When your API serves multiple clients (web + iOS + Android + third-party integrations), when you need independent scaling, when you need a non-JavaScript backend, or when your backend team is specialized enough to warrant its own codebase.

### What's the difference between API Routes and Route Handlers?

API Routes live in `pages/api/*.ts` (Pages Router) and use Node's `req`/`res` objects. Route Handlers live in `app/api/*/route.ts` (App Router) and use Web Platform `Request`/`Response`. Route Handlers are the modern pattern.

### Can I use Route Handlers and Server Actions together?

Yes, and you should. Route Handlers serve external clients and webhooks; Server Actions serve your own React components. They coexist naturally in the App Router.

### Is Server Actions replacing API Routes?

No. Server Actions replace the boilerplate around form submissions and mutations from your own UI. Route Handlers are still the right choice for webhooks, public APIs, and any endpoint external clients call.

### Can I use GitHub Actions with Next.js?

Yes, but "GitHub Actions" is a CI/CD platform, not an API pattern. GitHub Actions runs your tests and deploys your Next.js app. It doesn't replace or compete with any of the Next.js API patterns.

### Which is faster: Next.js API Routes or a separate REST API?

Depends on the deployment. On Vercel, Route Handlers run in serverless functions that cold-start in ~100–200ms. A dedicated Express/Fastify server with a warm container typically responds in 5–20ms. For low-traffic apps, cold starts dominate. For high-traffic apps, a dedicated server is meaningfully faster. See our [Bun vs Node performance](/blog/bun-vs-node-performance) guide for runtime benchmarks.

---

_Need help choosing between Next.js built-in routes and a separate REST API, or migrating a legacy API to Route Handlers? Red Surge Technology builds modern Next.js architectures that scale. [Get in touch](/contact) to discuss your project._
