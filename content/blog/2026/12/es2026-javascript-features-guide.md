---
title: "JavaScript in 2026: The ES2026 Features That Actually Matter"
date: "2026-12-18T10:00:00.000Z"
excerpt: "ES2026 is ratified. Here are the seven features worth adopting now—Array.fromAsync, Error.isError, Iterator.concat, Map upsert, JSON.rawJSON, and friends—plus the two big proposals still landing."
cover_image: "/images/blog/uploads/es2026-javascript-features-guide.webp"
seo_title: "ES2026 JavaScript Features: What's New and Worth Using"
seo_description: "ECMAScript 2026 is finalized. Learn Array.fromAsync, Error.isError, Iterator.concat, Map.getOrInsert, JSON.rawJSON, Uint8Array base64, and Math.sumPrecise with examples."
author_name: "Collin Stewart"
tags:
  - JavaScript
  - ES2026
  - ECMAScript
  - Web Development
  - Frontend
category: "JavaScript"
reading_time: 14
featured: false
no_index: false
---

ECMAScript 2026 was ratified on June 30, 2026. It's the 17th edition of the specification, and it lands with seven feature proposals finalized alongside two much larger efforts—Temporal and Explicit Resource Management—that have been in the works for years.

If you've been ignoring JavaScript release notes because they used to be one small feature a year, now is a good time to start paying attention. ES2026 is a meaningful release, and several of these features replace patterns you've almost certainly written by hand.

Here's what shipped, what's worth using today, and what still needs a polyfill or a build step.

## Quick answer: what's new in ES2026?

| Feature                                       | What it replaces                         | Node support |
| --------------------------------------------- | ---------------------------------------- | ------------ |
| **`Array.fromAsync`**                         | Manual `for await` collection loops      | Node 22+     |
| **`Error.isError`**                           | `instanceof Error` and cross-realm hacks | Node 24+     |
| **`Iterator.concat`**                         | Spread-based iterator chaining           | Node 22+     |
| **`Map.getOrInsert` / `getOrInsertComputed`** | `has` + `get` + `set` dance              | Node 24+     |
| **`JSON.rawJSON`**                            | String escaping for large numbers        | Node 22+     |
| **`Uint8Array` base64/hex**                   | `Buffer.toString('base64')`, atob/btoa   | Node 22+     |
| **`Math.sumPrecise`**                         | Manual Kahan summation                   | Node 22+     |

The two that aren't in that table but matter more than any single feature: **Temporal** reached Stage 4 in March 2026 and is part of the ES2026 specification, and **Explicit Resource Management** (`using` / `await using`) reached Stage 4 in May 2026.

## 1. Array.fromAsync: collecting async iterables

`Array.from` has accepted iterables and array-likes for a decade, but it has never handled async iterables. That meant collecting the results of an async generator required a loop or `Promise.all` with extra array handling.

```javascript
// Before
const results = [];
for await (const item of asyncGenerator()) {
  results.push(item);
}

// ES2026
const results = await Array.fromAsync(asyncGenerator());
```

It also accepts a mapper function, the same way `Array.from` does:

```javascript
const normalized = await Array.fromAsync(asyncSource, async (value) =>
  normalize(value),
);
```

The mapper can be async, which is the part `Promise.all` didn't handle cleanly—`Array.fromAsync` awaits each mapped value in order.

**Where it pays off:** data pipelines, paginated API clients, async generators that yield database rows, anything where you're collecting streaming data into an array before processing it.

If you've been working with the [Fetch API and async/await](/blog/how-to-use-the-javascript-fetch-api-with-async-await), this is the companion feature for when the response is an async stream rather than a single JSON body.

## 2. Error.isError: the cross-realm fix

`instanceof Error` has a well-known failure mode: it doesn't work across realms. An error thrown in an iframe, a worker, or a `vm` context is still an `Error`, but `instanceof` returns `false` because the prototype chain points at a different `Error` constructor.

The old workaround was duck-typing:

```javascript
// The hack everyone wrote
function isError(value) {
  return (
    value instanceof Error ||
    (typeof value === "object" &&
      value !== null &&
      typeof value.message === "string" &&
      typeof value.name === "string")
  );
}
```

ES2026 adds a real answer:

```javascript
Error.isError(new TypeError("oops")); // true
Error.isError({ name: "TypeError" }); // false
Error.isError(iframeError); // true, across realms
```

This matters most in code that already does defensive error handling—which, if you've read our [TypeScript error handling best practices](/blog/typescript-error-handling-best-practices), you probably do. The cross-realm case is the one that used to be genuinely unfixable without a library.

## 3. Iterator.concat: composing iterators cleanly

`Iterator.concat` takes multiple iterators and returns a single iterator that yields from each in order. It's the iterator equivalent of array concatenation, and it avoids materializing intermediate arrays.

```javascript
const combined = Iterator.concat(
  [1, 2, 3].values(),
  [4, 5].values(),
  new Set([6, 7]).values(),
);

[...combined]; // [1, 2, 3, 4, 5, 6, 7]
```

It's lazy, so if you only consume the first few items, the later iterators aren't touched. That's the difference from `[...a, ...b]`, which evaluates everything eagerly.

**Where it pays off:** pagination, where you're chaining page iterators, or any pipeline that consumes multiple sources in sequence without needing them all in memory.

## 4. Map upsert: getOrInsert and getOrInsertComputed

The "insert if missing, otherwise return existing" pattern is one of the most-written bits of JavaScript. Maps got two methods for it:

```javascript
const counts = new Map();

// Before
if (!counts.has(key)) {
  counts.set(key, 0);
}
counts.set(key, counts.get(key) + 1);

// ES2026
counts.set(key, counts.getOrInsert(key, 0) + 1);
```

`getOrInsertComputed` takes a callback that runs only when the key is missing, which is the version you want when the default value is expensive to compute:

```javascript
const cache = new Map();

const entry = cache.getOrInsertComputed(id, () => buildExpensiveEntry(id));
```

Note the naming: `getOrInsert` inserts the provided value, `getOrInsertComputed` calls the callback. Both return the stored value. WeakMap gets the same two methods.

This is a small feature that removes a genuinely frequent source of bugs—the `has`/`get`/`set` sequence is easy to get wrong in concurrent or recursive code, and a single method makes the intent clear.

## 5. JSON.rawJSON: preserving large numbers

`JSON.stringify` loses precision on integers above `Number.MAX_SAFE_INTEGER`. That's the reason `JSON.parse` has a `reviver` and why large IDs get stored as strings in half the APIs you've ever integrated with.

`JSON.rawJSON` lets you mark a string as already-serialized JSON, so `JSON.stringify` passes it through untouched:

```javascript
const bigId = JSON.rawJSON("9007199254740993");

JSON.stringify({ id: bigId });
// '{"id":9007199254740993}'
```

Without it, the same object would serialize as `{"id":9007199254740992}`—off by one, silently.

There's also `JSON.parse` source text access, which gives the reviver access to the raw source for a value. Combined with `rawJSON`, that makes round-tripping large integers possible without a custom serializer.

## 6. Uint8Array base64 and hex

`Uint8Array` now has built-in methods for base64 and hex encoding and decoding, which means `btoa`/`atob` and `Buffer.toString('base64')` are no longer the only options.

```javascript
const bytes = new Uint8Array([72, 101, 108, 108, 111]);

bytes.toBase64(); // "SGVsbG8="
bytes.toHex(); // "48656c6c6f"

Uint8Array.fromBase64("SGVsbG8="); // Uint8Array [72, 101, 108, 108, 111]
Uint8Array.fromHex("48656c6c6f"); // same
```

This is a real quality-of-life improvement for anything working with binary data—file uploads, hashing, crypto, WebSocket binary frames. It also avoids the encoding quirks of `btoa` with non-Latin1 strings.

## 7. Math.sumPrecise: floating-point summation that doesn't drift

Summing a list of floats in JavaScript accumulates error. That's not a JavaScript bug—it's how IEEE 754 works—but the consequence is that `[0.1, 0.2, 0.3].reduce((a, b) => a + b)` doesn't equal `0.6`.

`Math.sumPrecise` uses a more careful summation algorithm (similar to Kahan summation) that reduces the accumulated error:

```javascript
const values = [1e20, 1, -1e20];

values.reduce((a, b) => a + b, 0); // 0 (the 1 got lost)
Math.sumPrecise(values); // 1
```

**Where it pays off:** financial calculations, scientific data, anything where you're summing many values and the result needs to be trustworthy.

## The two big proposals that are still landing

### Temporal

Temporal reached Stage 4 in March 2026. It's a full replacement for `Date`, with immutable objects, first-class time zones, durations, calendars, and explicit types for plain dates, zoned times, and instants.

```javascript
const now = Temporal.Now.zonedDateTimeISO();
const deadline = now.add({ days: 7, hours: 2 });

deadline.toLocaleString("en-US", { dateStyle: "long", timeStyle: "short" });
```

Temporal is enormous—hundreds of methods and concepts—and it's shipping gradually across engines. If you're doing anything with dates that involves time zones, DST transitions, or arithmetic across months, it's worth reading up on now. The `Date` API hasn't been replaced since 1995, and Temporal is the replacement.

### Explicit Resource Management

`using` and `await using` reached Stage 4 in May 2026. The syntax declares a resource that gets disposed when the block exits, using a `Symbol.dispose` or `Symbol.asyncDispose` method:

```javascript
class FileHandle {
  [Symbol.dispose]() {
    // close the handle
  }
}

{
  using file = new FileHandle("data.txt");
  // ...use the file
}
// file[Symbol.dispose]() runs automatically, even on throw
```

This is the JavaScript equivalent of Python's `with` or C#'s `using`. It's supported in Node 24, and it replaces the try/finally pattern for resource cleanup.

## What this means for the code you write today

If you're writing modern JavaScript in 2026, the features worth reaching for immediately are the ones that remove boilerplate you'd otherwise write by hand:

- `Array.fromAsync` for collecting async iterables
- `Error.isError` for cross-realm error checks
- `Map.getOrInsert` for the cache pattern
- `JSON.rawJSON` for large numbers
- `Math.sumPrecise` for financial or scientific sums

The ones to watch rather than adopt wholesale are Temporal and Explicit Resource Management. They're both standard now, but engine coverage is still rolling out. Check caniuse or the Node release notes for your target runtime before you drop them in.

And if you're curious how these language features interact with the type system, our [TypeScript 7 migration guide](/blog/typescript-7-go-rewrite-migration-guide) covers the compiler side—Temporal and `using` both have type definitions in the standard library.

## Common mistakes with ES2026 features

**Assuming `Error.isError` replaces type narrowing in TypeScript.** It doesn't. In TypeScript, `error instanceof Error` still narrows the type; `Error.isError` checks at runtime. You often want both.

**Using `Array.fromAsync` on a sync iterable.** It works, but it wraps the result in a Promise for no reason. Use `Array.from` if the source is synchronous.

**Expecting `JSON.rawJSON` to validate.** It marks a string as already-serialized JSON, but it doesn't check that it _is_ valid JSON. Pass invalid JSON and you get invalid output.

**Reaching for Temporal in a library without a polyfill.** Temporal's polyfill is good but large. For a library, consider keeping `Date` for simple cases and letting consumers opt in to Temporal.

**Assuming `using` works in browsers today.** Node 24 supports it; browser support is still arriving. For browser code, keep the try/finally pattern until coverage is broad enough.

## Wrapping up

ES2026 is a quiet but substantial release. The seven finalized features each solve a real problem—async iterables, cross-realm errors, iterator composition, map upserts, large-number JSON, binary encoding, and precise summation—and they're all small enough to adopt incrementally.

Temporal and Explicit Resource Management are the bigger story, and they'll take longer to filter into everyday code. But they're both standard now, which means the polyfills are stable and the browser support will keep widening.

If you're maintaining a JavaScript codebase, the practical move is to pick the two or three features from the finalized list that match patterns you write repeatedly, and adopt those. The rest will be there when you need them.

For the broader JavaScript fundamentals these build on, see our [JavaScript closures explained](/blog/javascript-closures-explained) and [JavaScript debounce vs throttle](/blog/javascript-debounce-vs-throttle) guides. For the tooling that compiles your JavaScript, our [Biome vs ESLint vs Prettier](/blog/biome-vs-eslint-vs-prettier-2026) comparison covers the linting side, and our [npm vs pnpm vs yarn](/blog/npm-vs-pnpm-vs-yarn-2026) guide covers the package manager.

## Frequently asked questions

### What is ES2026?

ECMAScript 2026 (ES2026) is the 17th edition of the JavaScript specification, ratified on June 30, 2026. It includes seven finalized feature proposals: `Array.fromAsync`, `Error.isError`, `Math.sumPrecise`, `Uint8Array` base64/hex conversion, `Iterator.concat`, Map/WeakMap upsert, and JSON source text access. It also includes Temporal, which reached Stage 4 in March 2026.

### Is `Array.fromAsync` supported in Node.js?

Yes, in Node 22 and later. It's also supported in modern browsers—Chrome 121+, Safari 16.4+, Firefox 115+. For older environments, `core-js` provides a polyfill.

### What does `Error.isError` do?

It reliably checks whether a value is an Error object, including errors created in another realm (iframe, worker, VM context) where `instanceof Error` returns false. It's a static method on the `Error` constructor, available in Node 24+ and modern browsers.

### What is `JSON.rawJSON`?

A static method that marks a string as already-serialized JSON, so `JSON.stringify` passes it through without escaping or re-parsing. It's used to preserve large integers and exact numeric representations that would otherwise lose precision.

### What is `Iterator.concat`?

A static method on `Iterator` that takes multiple iterators and returns a single lazy iterator yielding from each in order. It's the iterator equivalent of array concatenation, without materializing intermediate arrays.

### What are `Map.getOrInsert` and `getOrInsertComputed`?

Methods on `Map` and `WeakMap` that return the existing value for a key, or insert a new value if the key is missing. `getOrInsert` takes a value, `getOrInsertComputed` takes a callback that runs only on a miss.

### Is Temporal part of ES2026?

Yes. Temporal reached Stage 4 in March 2026 and is included in the ES2026 specification. It's a replacement for `Date` with immutable objects, time zones, calendars, and durations. Engine support is still rolling out, so check your target runtime.

### What is Explicit Resource Management?

A JavaScript feature that adds `using` and `await using` declarations for deterministic resource cleanup. When a block exits, the resource's `Symbol.dispose` or `Symbol.asyncDispose` method runs automatically, even on throw. It reached Stage 4 in May 2026 and is supported in Node 24+.

### Do I need a polyfill for ES2026 features?

It depends on your runtime. `Array.fromAsync`, `Error.isError`, `Iterator.concat`, `Map.getOrInsert`, `JSON.rawJSON`, `Uint8Array` base64/hex, and `Math.sumPrecise` are all in Node 22+ and modern browsers. Temporal and Explicit Resource Management are newer and may need a polyfill for older runtimes.

### What is `Math.sumPrecise`?

A method that sums an iterable of numbers with reduced floating-point error, using a more careful summation algorithm than a naive reduce. It's useful for financial and scientific calculations where accumulated error matters.

---

_Working on a JavaScript codebase and wondering which ES2026 features to adopt first? Red Surge Technology helps teams modernize JavaScript without breaking production. [Get in touch](/contact) to discuss your upgrade path._
