---
title: "React Testing Library Best Practices: userEvent vs fireEvent and the Patterns That Actually Matter"
date: "2026-12-14T10:00:00.000Z"
excerpt: "Most React Testing Library tutorials teach 2020 patterns. userEvent is async-only now, fireEvent skips real interaction, and manual act() is a smell. Here's what to do instead."
cover_image: "/images/blog/uploads/react-testing-library-best-practices.webp"
seo_title: "React Testing Library Best Practices: userEvent vs fireEvent (2026)"
seo_description: "React Testing Library best practices for 2026. userEvent vs fireEvent, query priority, findBy vs waitFor, MSW for network mocking, and the mistakes AI assistants repeat."
author_name: "Collin Stewart"
tags:
  - React
  - Testing
  - React Testing Library
  - JavaScript
  - Web Development
category: "JavaScript"
reading_time: 15
featured: false
no_index: false
---

A lot of React Testing Library tutorials are stuck in 2020. They use `fireEvent` everywhere. They call `userEvent.click()` synchronously. They wrap things in manual `act()`. They destructure queries from `render()` instead of using `screen`.

It's not because those tutorials were wrong when they were written. It's because the API changed, the recommended patterns changed, and the average AI assistant is trained on the old material. If you've noticed that generated tests look like they came from a different era of the library, that's why — the model learned from RTL 12-13 code, where `userEvent` was synchronous and `fireEvent` was the default.

This guide covers what the current patterns actually are, starting with the single decision that matters most: `userEvent` versus `fireEvent`.

If you're still choosing a test runner, our [Vitest vs Jest comparison](/blog/vitest-vs-jest-2026) covers that layer. If you're working on the end-to-end layer, [Playwright vs Cypress](/blog/playwright-vs-cypress-2026) covers that one. This post is about the component layer in between.

## Quick answer: the decisions that matter

| Question                                   | Answer                                                                        |
| ------------------------------------------ | ----------------------------------------------------------------------------- |
| **userEvent or fireEvent?**                | **userEvent** by default. `fireEvent` for precise, non-user-initiated events. |
| **Synchronous or async?**                  | **Async.** `const user = userEvent.setup()`, then `await user.click(el)`.     |
| **Destructure from render or use screen?** | **`screen`.** Always.                                                         |
| **findBy, getBy, or queryBy?**             | `getBy` for present, `queryBy` for absent, `findBy` for async.                |
| **waitFor or findBy?**                     | **`findBy`** when you can. `waitFor` only for compound conditions.            |
| **Manual act()?**                          | **Almost never.** RTL wraps rendering and user interactions for you.          |
| **Mock fetch or use MSW?**                 | **MSW** for anything network-adjacent.                                        |
| **Which query type first?**                | `getByRole`. It's the closest thing to how a user finds an element.           |

The rest of this post is the reasoning behind each of those.

## userEvent vs fireEvent: the one that actually matters

This is the decision that shapes everything else. Getting it wrong produces tests that pass even when the component is broken.

`fireEvent` dispatches a single DOM event directly on an element. `fireEvent.click(button)` fires a `click` event. That's it. It skips everything a real browser does.

`userEvent` simulates the full interaction. `await user.click(button)` moves the pointer, checks the element is visible and not disabled, checks it's not covered by another element, fires pointer events, fires mouse events, fires the click, and handles focus changes along the way. It also fires multiple events where the browser would — because a real click isn't one event.

The practical difference shows up in exactly the cases where your component is subtly broken:

```javascript
// fireEvent — passes even if the button is disabled
fireEvent.click(button);
// Component has onClick handler that fires. Test passes.
// Real user: cannot click a disabled button. Bug ships.

// userEvent — fails because a user couldn't click it
await user.click(button);
// Throws: "Unable to perform pointer interaction as the element has
// `pointer-events: none` or `disabled`."
```

That's the whole argument. `fireEvent` tests whether your handler is wired up. `userEvent` tests whether a user could actually trigger it.

### The current API is async

This is the change most old tutorials get wrong. Since user-event v14, every method is async and you call `setup()` first:

```javascript
import userEvent from "@testing-library/user-event";

test("submits the form", async () => {
  const user = userEvent.setup();
  render(<LoginForm />);

  await user.type(screen.getByLabelText(/email/i), "a@b.com");
  await user.type(screen.getByLabelText(/password/i), "hunter2");
  await user.click(screen.getByRole("button", { name: /sign in/i }));

  expect(await screen.findByText(/welcome/i)).toBeInTheDocument();
});
```

Before v14 it was synchronous — `userEvent.click(el)` with no `await` and no `setup()`. If you see that pattern in a tutorial or a generated test, it's out of date.

### When fireEvent is still correct

`fireEvent` isn't obsolete. It's the right tool when you need to trigger something a user _can't_ do through normal interaction:

- Dispatching a custom event
- Testing a `scroll` handler
- Triggering `mouseEnter` on a component that needs a specific event
- Testing a handler that only listens for `blur` without a full focus/blur sequence

The rule from the Testing Library docs is straightforward: prefer `userEvent` for anything resembling a user action. Reach for `fireEvent` when you need precise control over a specific DOM event.

## Query priority: how to select elements

RTL gives you about a dozen query functions. They're not interchangeable, and the order you reach for them matters more than which one works.

**1. `getByRole`** — the default choice. It queries by ARIA role and accessible name. If your markup is accessible, this is how a screen reader user finds the element, which means it's how you should find it in tests.

```javascript
screen.getByRole("button", { name: /save/i });
screen.getByRole("textbox", { name: /email/i });
screen.getByRole("heading", { level: 2 });
```

This has a nice side effect: if `getByRole` can't find your button, there's a decent chance your button isn't actually accessible. The test failure is doing double duty as an accessibility check. Our [accessibility checklist for developers](/blog/accessibility-checklist-for-developers) covers the related criteria.

**2. `getByLabelText`** — for form fields. Queries by the associated `<label>` text.

**3. `getByPlaceholderText`** — when there's no label (which is a problem, but it happens).

**4. `getByText`** — for non-interactive content. Paragraphs, spans, headings you can't reach by role.

**5. `getByDisplayValue`** — for form fields with a specific current value.

**6. `getByTestId`** — the last resort. Adding a `data-testid` means you've given up on querying by what the user sees. It's legitimate for things that genuinely have no accessible representation, but it should be rare.

The priority order comes from the Testing Library documentation, and the reasoning is simple: the higher up the list you go, the closer you are to how a real user finds the element. A test that queries by role is resilient to refactoring. A test that queries by `data-testid` breaks when someone renames the attribute, and it tells you nothing about whether the component is usable.

### getBy, queryBy, findBy

The three prefixes do different things, and mixing them up causes tests that pass when they shouldn't:

| Prefix        | Use when                          | Returns                                     |
| ------------- | --------------------------------- | ------------------------------------------- |
| **`getBy`**   | Element should exist now          | Throws if missing                           |
| **`queryBy`** | Asserting the element is _absent_ | `null` if missing, throws if multiple match |
| **`findBy`**  | Element will appear async         | Promise; rejects if it never appears        |

```javascript
// Exists immediately
expect(screen.getByText(/error/i)).toBeInTheDocument();

// Does not exist
expect(screen.queryByText(/error/i)).not.toBeInTheDocument();

// Appears after an async operation
expect(await screen.findByText(/saved/i)).toBeInTheDocument();
```

Using `getBy` for something that appears asynchronously produces a confusing failure. Using `queryBy` for something that should exist means your assertion has to be `not.toBeNull()`, which reads worse and gives a worse error when it fails.

## Async: findBy before waitFor before act

Async is where most RTL tests go wrong. There are three tools and a clear order to reach for them.

### 1. findBy

If you're waiting for an element to appear, `findBy` is the whole solution. It retries internally until the element shows up or the timeout expires.

```javascript
const successMessage = await screen.findByText(/upload complete/i);
expect(successMessage).toBeInTheDocument();
```

### 2. waitFor

`waitFor` is for when you can't express the wait as "this element appears" — for example, waiting for an assertion to become true, or for a state change that doesn't render a new element.

```javascript
await waitFor(() => {
  expect(mockOnSave).toHaveBeenCalledTimes(1);
});
```

If you find yourself writing `waitFor(() => expect(screen.getByText(...)))`, replace it with `findByText`. It's the same thing, but with better error messages and less code.

### 3. act

Here's the pattern that's most often wrong: wrapping things in manual `act()`.

```javascript
// This is usually a smell
await act(async () => {
  await user.click(button);
});
```

RTL wraps `render()`, `fireEvent`, and `userEvent` in `act()` automatically. If a test needs manual `act()`, it usually means something else is triggering a state update outside of React's awareness — a real timer, a subscription, a promise chain that isn't awaited. The fix is to await the right thing, not to wrap the symptom.

There are legitimate uses of `act()` — testing a hook directly with `renderHook`, for example. But in component tests, manual `act()` is usually a signal that an await is missing somewhere.

## Network mocking: use MSW

Mocking `fetch` or `axios` directly is brittle. It couples your tests to the HTTP library you happen to be using, and it breaks when you swap that library out.

MSW (Mock Service Worker) intercepts requests at the network level, so the component under test makes a real `fetch` call and MSW returns a mocked response. The component code doesn't change between test and production.

```javascript
import { http, HttpResponse } from "msw";
import { setupServer } from "msw/node";

const server = setupServer(
  http.get("/api/user", () => {
    return HttpResponse.json({ name: "Collin" });
  }),
);

beforeAll(() => server.listen());
afterEach(() => server.resetHandlers());
afterAll(() => server.close());

test("renders the user name", async () => {
  render(<Profile />);
  expect(await screen.findByText("Collin")).toBeInTheDocument();
});
```

The payoff is that tests exercise the same code path as production. Your `fetch` call, your error handling, your loading state — all of it runs, with only the network response swapped.

If you're working with the Fetch API directly, our [JavaScript Fetch API with async await](/blog/how-to-use-the-javascript-fetch-api-with-async-await) guide covers the patterns that MSW is intercepting.

## React 19 specifics: what changed in RTL v16

React 19 support landed in React Testing Library **v16.1.0**. If you're seeing `ERESOLVE` peer dependency errors after upgrading React, the fix is upgrading RTL — not downgrading React.

Two versions after that added React 19–specific behavior:

- **v16.2.0** forwarded `onCaughtError` and `onRecoverableError` to React 19's root options. `onUncaughtError` is rejected at runtime.
- **v16.3.3** (August 2026) fixed an `act()` re-entrancy bug when dispatching events.

The practical takeaway: on React 19, pin RTL at **16.3.x or later**. Earlier 16.x versions will work but may produce the act() re-entrancy warning under certain event sequences.

If you're migrating to React 19, our [React 19 features guide](/blog/react-19-features-2026) covers what changed in the framework itself. Testing is one of the places where the version mismatch shows up first.

## Common mistakes

**Using `fireEvent` for everything.** Covered above. `userEvent` is the default now.

**Synchronous `userEvent.click()`.** Out of date since user-event v14. If a test doesn't await user events, it's testing the wrong thing or racing.

**Destructuring from `render()`.** `const { getByText } = render(...)` works, but `screen.getByText` is the recommended pattern. It avoids a class of scoping bugs where a destructured query points at the wrong render.

**`waitFor` wrapping a `getBy`.** Replace with `findBy`. Less code, better failure messages.

**Manual `act()` everywhere.** Usually a missing await, not a missing act.

**`getByTestId` as the primary query.** It means you're not testing what the user sees. Use role-based queries when you can.

**Asserting on implementation details.** `expect(component.state.isOpen).toBe(true)` tests the implementation. `expect(screen.getByRole('dialog')).toBeVisible()` tests the behavior. The second one survives a refactor; the first one doesn't.

**Snapshot tests on large components.** A snapshot of a 200-line component fails whenever anything changes, which means people run `-u` without reading the diff. Snapshots are useful for small, stable output; they're a liability for anything else.

**Not awaiting a state update before asserting.** This is the single most common cause of flaky RTL tests. If an assertion passes locally and fails in CI, look for a missing `await` first.

## A real story: the test suite that passed while the app was broken

A team I worked with had a component test suite of about 400 tests. Green on every PR. Then a bug shipped: a "Delete" button in a settings panel was disabled while a save was pending, but the click handler was still firing on the disabled state because the component checked the wrong flag.

The tests didn't catch it because every test used `fireEvent.click(deleteButton)`. `fireEvent` dispatches the click regardless of `disabled`, so the handler ran, the mock API was called, the assertion passed. The test was verifying that the handler existed — not that a user could trigger it.

We converted the suite to `userEvent` over a week. About 30 tests failed immediately. Most were the same pattern: `fireEvent` firing on elements that were disabled, hidden, or covered. A few were genuine component bugs that had been invisible because the tests were reaching around the user.

The conversion also surfaced a second problem: about 40 tests were calling `userEvent.click()` synchronously, left over from before v14. Those tests were racing the event loop and passing by luck. Adding `await` fixed the flakiness that the team had been attributing to CI instability.

The lesson wasn't that `fireEvent` is bad. It was that `fireEvent` tests a different thing than the one the team thought they were testing. If your test suite is built on `fireEvent`, that's worth auditing.

## The migration checklist, if you're on old patterns

If you're auditing an existing suite:

1. **Find every `fireEvent` call.** For each one, ask: is this simulating a user action? If yes, convert to `userEvent`. If it's a precise DOM event, keep it.
2. **Find every synchronous `userEvent` call.** Add `userEvent.setup()` at the top of the test and `await` every interaction.
3. **Replace `waitFor` + `getBy` with `findBy`.**
4. **Remove manual `act()` wraps** and fix the underlying missing await.
5. **Replace destructured queries** with `screen`.
6. **Upgrade to RTL 16.3.x+** if you're on React 19.

For most suites, that's a couple of days of mechanical work. The failures it surfaces are the point.

## Wrapping up

React Testing Library hasn't changed its philosophy — test the way a user interacts with the component, not the implementation. What changed is the API: `userEvent` is async, `screen` is preferred, `findBy` replaces most `waitFor`, and `fireEvent` is for the edge cases rather than the default.

If your tests were written against the older patterns, the suite isn't wrong so much as it's testing a different thing than you think. `fireEvent` verifies handlers are wired. `userEvent` verifies a user could trigger them. Those aren't the same, and the difference shows up exactly when it matters.

For the test runner underneath, see our [Vitest vs Jest comparison](/blog/vitest-vs-jest-2026). For the end-to-end layer, our [Playwright vs Cypress](/blog/playwright-vs-cypress-2026) breakdown covers it. And if you're testing forms specifically, our [React controlled vs uncontrolled](/blog/react-controlled-vs-uncontrolled) guide covers the component patterns that make them easier to test.

## Frequently asked questions

### Should I use userEvent or fireEvent?

Use `userEvent` by default. It simulates the full interaction a real browser would perform, including checking that the element is visible, enabled, and not covered. `fireEvent` dispatches a single DOM event and skips all of that. Reach for `fireEvent` only when you need precise control over a specific event that a user couldn't trigger normally.

### Is userEvent async?

Yes. Since user-event v14, every method is async. You call `const user = userEvent.setup()` at the top of the test, then `await user.click(element)`. Synchronous `userEvent.click()` is the pre-v14 API and is out of date.

### What's the difference between getBy, queryBy, and findBy?

`getBy` expects the element to exist and throws if it doesn't. `queryBy` returns `null` if the element is missing — it's for asserting absence. `findBy` returns a promise and retries until the element appears — it's for async content.

### Should I use screen or destructure from render?

Use `screen`. It's the recommended pattern, avoids scoping bugs, and means you don't have to pass queries around or destructure them per test.

### Do I need act() in React Testing Library?

Almost never in component tests. RTL wraps `render()`, `fireEvent`, and `userEvent` in `act()` automatically. Manual `act()` usually indicates a missing await somewhere else. It's legitimate when testing hooks directly with `renderHook`.

### What's the best way to mock API calls in React Testing Library?

MSW (Mock Service Worker). It intercepts requests at the network level, so your component makes a real `fetch` call and gets a mocked response. That's more realistic than mocking `fetch` directly and doesn't couple the test to the HTTP library.

### Does React Testing Library support React 19?

Yes, from v16.1.0. If you see `ERESOLVE` errors after upgrading React, upgrade RTL rather than downgrading React. Use v16.3.x or later for the act() re-entrancy fix from August 2026.

### Why does my test pass locally but fail in CI?

Usually a missing `await` on a user event or an async query. The second most common cause is a synchronous `userEvent` call from the old API. Look for a missing `await` before you blame CI.

### What query should I use for a button?

`screen.getByRole('button', { name: /save/i })`. Role-based queries are the closest match to how a user finds the element, and they fail loudly if the element isn't accessible. Fall back to `getByTestId` only when there's no accessible way to query.

### Are snapshot tests still worth it?

For small, stable output, yes. For large components, no. A snapshot of a 200-line component fails on every change, which trains people to update it without reading. Prefer explicit assertions on the behaviour you care about.

---

_Testing suite full of fireEvent calls that pass even when the component is broken? Red Surge Technology helps teams build test suites that actually catch regressions. [Get in touch](/contact) to discuss your project._
