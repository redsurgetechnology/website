---
title: "Biome vs ESLint vs Prettier in 2026: Is the Rust Toolchain Ready?"
date: "2026-12-15T10:00:00.000Z"
excerpt: "Biome is 15–20x faster than ESLint + Prettier and now does type-aware linting. But ESLint v10 and TypeScript 7 complicate the migration. Here's when to switch and when to stay."
cover_image: "/images/blog/uploads/biome-vs-eslint-vs-prettier-2026.webp"
seo_title: "Biome vs ESLint vs Prettier 2026: Should You Switch?"
seo_description: "Biome vs ESLint vs Prettier compared for 2026. Covers the 15–20x speed gap, type-aware linting without tsc, ESLint v10 flat config, Oxlint, and the migration path."
author_name: "Collin Stewart"
tags:
  - Biome
  - ESLint
  - Prettier
  - JavaScript
  - Tooling
category: "JavaScript"
reading_time: 15
featured: false
no_index: false
---

Every JavaScript project has the same three-tool dance. ESLint for linting, Prettier for formatting, and a config file for each of them. Plus `eslint-config-prettier` to stop them fighting. Plus the plugin for your framework, the plugin for your test runner, the plugin for your import order, and the TypeScript parser that ties it all together.

It works. It has worked for years. It's also slow, and by 2026 the noise about replacing it has become a serious decision rather than a thought experiment.

Biome is a single Rust binary that does linting, formatting, and import sorting in one pass with one config file. The published benchmarks put it **15–20x faster than ESLint + Prettier**, and in at least one real-world measurement on a 4,800-file codebase, **ESLint + Prettier took about 28 seconds while Biome took about 1.3 seconds** — with Oxlint at roughly 0.7 seconds.

That's not a rounding error. That's the difference between a pre-commit hook you tolerate and one you don't notice.

But speed isn't the whole story, and this is where most "just use Biome" posts stop being honest. ESLint v10 shipped in February 2026 with flat config as the only option, and there's a live compatibility conflict between typescript-eslint and TypeScript 7 that nobody expected. If you're planning a toolchain upgrade, the timing matters.

This guide covers what each tool actually does in 2026, where Biome genuinely wins, where it doesn't, and the migration path that doesn't break your CI.

If you're also planning a compiler upgrade, our [TypeScript 7 migration guide](/blog/typescript-7-go-rewrite-migration-guide) covers the Go rewrite — and there's a specific interaction with typescript-eslint worth knowing about, covered below.

## Quick answer: should you use Biome in 2026?

| Your situation                                       | Use this                           |
| ---------------------------------------------------- | ---------------------------------- |
| **New project, TypeScript or JavaScript**            | **Biome**                          |
| **Existing ESLint setup with heavy custom plugins**  | **Stay on ESLint + Prettier**      |
| **Next.js app with `eslint-config-next`**            | **Keep ESLint** (or hybrid)        |
| **Very large monorepo where lint time dominates CI** | **Biome or Oxlint**                |
| **You need maximum type-aware rule coverage**        | **ESLint + typescript-eslint**     |
| **You're migrating to TypeScript 7**                 | **Biome** — see the conflict below |

**Default recommendation: Biome for new projects.** The speed and the single-config simplicity outweigh the smaller rule set for most codebases. **Stay on ESLint if you have real investment in its plugin ecosystem** — Next.js configs, custom rules, framework-specific plugins with no Biome equivalent.

**The hybrid is legitimate.** Plenty of teams run Biome for formatting and ESLint for the specialized lint rules. It's two configs, but it's also the pragmatic answer when the ESLint plugins are load-bearing.

## What Biome actually is

Biome is a single Rust binary that handles three jobs that used to be three tools:

- **Linting** — 500+ lint rules as of v2.5 (June 2026)
- **Formatting** — **97% compatible with Prettier output**, so your diff noise is minimal
- **Import sorting** — organized automatically, no `eslint-plugin-import` needed

It has **zero npm dependencies** beyond the CLI itself. One `biome.json` replaces `.eslintrc.*`, `.prettierrc`, and whatever else was coordinating them.

The project grew out of Rome, which was forked and rebuilt after the original effort stalled. That history matters for one reason: the team inherited a full formatter and linter architecture rather than bolting linting onto a formatter.

```bash
# Initialize
bunx biome init

# Check everything (format + lint + organize imports)
bunx biome check --write src/

# CI mode — exits with error on any issue
bunx biome ci src/
```

```json
// biome.json — minimal
{
  "$schema": "https://biomejs.dev/schemas/2.3.0/schema.json",
  "vcs": { "enabled": true, "clientKind": "git", "useIgnoreFile": true },
  "formatter": {
    "enabled": true,
    "indentStyle": "space",
    "indentWidth": 2,
    "lineWidth": 100
  },
  "linter": { "enabled": true, "rules": { "recommended": true } }
}
```

The rule categories follow a familiar shape: `correctness`, `suspicious`, `style`, `complexity`, `performance`, `a11y`, `security`, and `recommended`.

## Biome 2.x: type-aware linting without the TypeScript compiler

The feature that changed the conversation was type-aware linting.

Historically, "type-aware lint rules" meant ESLint running `tsc` underneath. That's why ESLint is slow on large codebases — typed linting spawns a TypeScript process and does whole-project analysis.

Biome shipped **the first type-aware lint rules that don't rely on the TypeScript compiler**, using its own inference engine in Rust. Vercel sponsored the work. That's why the published numbers show Biome at a fraction of ESLint's time even with typed rules enabled.

The tradeoff is stated plainly in the project's own compatibility notes: **type-aware linting coverage sits at roughly 85% of what typescript-eslint provides**, and the rule set is narrower. So a complex codebase may have typed rules it relies on that Biome doesn't implement yet.

**GritQL plugins** are the extension path. You can write custom rules in GritQL — a query language for searching and transforming source — and Biome reports diagnostics from them. **Biome v2.6 (October 2026)** added **JavaScript plugins as a developer preview**, so you can ship custom lint rules in JavaScript rather than GritQL. That closes part of the plugin gap, though it's still early.

## The ESLint v10 situation

If you're staying on ESLint, you've probably already done the flat config migration.

**ESLint v10 shipped in February 2026**, and it's the only supported line now — v9 reached end of life on **August 6, 2026**. v10 removed the legacy eslintrc system entirely:

- `.eslintrc.*` and `.eslintignore` are ignored
- `ESLINT_USE_FLAT_CONFIG` is gone
- `eslint.config.js` is the only config format
- Config lookup starts from each linted file's directory, not the working directory
- Requires Node.js `^20.19.0 || ^22.13.0 || >=24`

None of that is surprising in itself. The flat config migration has been telegraphed for years. But the deadline passed this year, so if you haven't migrated, you're out of runway.

## The TypeScript 7 conflict nobody talks about

Here's the detail that turns "should I move to Biome?" from a preference question into a sequencing question.

**typescript-eslint v8 declares a peer dependency on `typescript >=4.8.4 <6.1.0`.** That means it doesn't support TypeScript 7. And it doesn't fail gracefully — pinning it to TS 7 crashes `typescript-estree` with `Cannot read properties of undefined (reading 'Cjs')`. The tracking issue was closed as not planned.

So if you're on the [TypeScript 7 migration path](/blog/typescript-7-go-rewrite-migration-guide) — and most teams are planning to be by 2027 — your linting options are narrower than you'd expect:

1. **Pin the lint-time TypeScript to 6.x** while the compiler you actually build with is 7
2. **Move to Biome**, which uses its own inference engine and doesn't care what version of TypeScript you compile with

That second option is a real argument for Biome that has nothing to do with speed. If you want type-aware linting without a TypeScript version coupling, Biome is currently the only tool that offers it.

## Oxlint: the third option

Oxlint is a Rust linter from the Oxc project. It's **linter-only** — formatting is a separate tool (`oxfmt`). On the benchmark numbers, it's the fastest of the three: on a 4,800-file codebase it ran in about **0.7 seconds** against Biome's 1.3 seconds, and one benchmark reported it **43x faster than ESLint** on a Next.js codebase of 403 files.

But the tradeoffs are real:

- **Linter only** — you still need a formatter
- **JS plugin support is alpha**
- **Custom-parser frameworks (Vue, Svelte, Angular) aren't fully supported**
- **Fewer rules than either alternative**

The practical pattern some large codebases use is a hybrid: **Oxlint first for speed, then ESLint for the rules Oxlint lacks**, with `eslint-plugin-oxlint` disabling the overlap. Two configs, but neither tool alone covers everything.

## So where does that leave the decision?

Here's the decision framework I'd actually use.

**Greenfield TypeScript project → Biome.** Single tool, single config, fast, and Prettier-compatible output means the formatting diff is minimal on day one.

**Existing project with heavy ESLint customization → stay.** If you have custom rules, framework plugins, or a config you depend on, the migration isn't worth the speed. Upgrade to flat config and v10 and move on.

**Next.js app → be careful.** Next.js ships `eslint-config-next` with framework-specific rules. If you're routing to that, don't hand-roll an ESLint config; either keep ESLint or run Biome for formatting alongside it.

**Huge monorepo where lint time dominates CI → Biome or Oxlint.** The gap only becomes painful once a codebase crosses into the thousands of files that large monorepos routinely hit. Below that, the speed difference is a nice-to-have rather than a blocker.

**Migrating to TypeScript 7 → Biome is the clean path.** Because of the typescript-eslint peer dependency situation, Biome removes the version coupling entirely.

## Migrating from ESLint and Prettier to Biome

Biome ships a migration command that converts your existing config:

```bash
# Convert ESLint config to biome.json
bunx biome migrate eslint --write

# Convert Prettier config
bunx biome migrate prettier --write
```

Then, per the official migration docs: **review the result before relying on it.** The command writes every formatter option explicitly so your current output is preserved — Biome's defaults differ from Prettier's, so it deliberately over-specifies to keep your formatting stable.

The full sequence:

1. Run both migrate commands.
2. Review `biome.json` and check which of your rules were ported and which were dropped.
3. Check the **rules and compatibility** docs for the differences that remain.
4. Remove ESLint, Prettier, and their plugins from your dependencies.
5. Replace the editor extensions with Biome's.
6. Run `biome ci` in CI and compare the output to what ESLint was reporting.

**Expect rule parity gaps.** A rule that ESLint checked and Biome doesn't will silently stop being enforced. Diff the rule lists before you delete the ESLint dependency — don't just delete it and assume.

## A real story: the 28-second pre-commit hook that got deleted

A team I worked with had a monorepo with about 4,500 files. Their pre-commit hook ran ESLint and Prettier on staged files. It took around 28 seconds. Every commit. Half the team had stopped using the hook and was committing with `--no-verify` instead, which meant the rules they thought they were enforcing weren't being enforced at all.

We ran `biome migrate eslint --write` and `biome migrate prettier --write`, diffed the rule lists, and found four rules in their ESLint config that Biome didn't implement. Two were stylistic and covered by Biome's defaults. Two were framework-specific and mattered.

The resolution was a hybrid: **Biome for formatting and 90% of linting, ESLint kept for the two framework rules.** The pre-commit hook dropped from 28 seconds to about 1.5 seconds. The team stopped using `--no-verify`. The two ESLint rules kept running in CI rather than pre-commit, which was the right place for them anyway.

The lesson wasn't "Biome wins." It was that the migration surfaced how much of the ESLint config was actually load-bearing. Two rules out of thirty. The other twenty-eight were either redundant, covered by Biome, or no longer catching anything.

## Common migration mistakes

**Deleting ESLint before diffing the rules.** Run both in parallel for a week, or at least compare the rule lists. Silent rule loss is the most common migration bug.

**Running Biome and Prettier on the same files.** Don't. Pick one formatter. Two formatters fighting over the same files is worse than either alone.

**Assuming 100% Prettier compatibility.** It's 97%. The last 3% is mostly edge cases in unusual constructs, but it can produce a one-time formatting diff across the codebase. Commit that diff separately so it doesn't pollute review.

**Forgetting the editor integration.** Half the value of formatting-on-save is editor integration. Replace the ESLint and Prettier extensions with Biome's, or you'll be running `biome check` manually forever.

**Expecting Biome to cover framework plugins.** Next.js, React hooks, and accessibility plugins have partial or no Biome equivalents. Check before you commit.

## The honest summary

Biome is genuinely fast, genuinely simple, and genuinely ready for new projects. The 15–20x speed gap is real and it's not marketing. The type-aware linting without `tsc` is an architectural advantage that matters more in 2026 than it did in 2024, because of the TypeScript 7 compatibility mess.

But it isn't a drop-in replacement for every codebase. Rule coverage is roughly 85% of typescript-eslint for typed rules. The plugin ecosystem is smaller and the JavaScript plugin system is still a developer preview. Framework-specific rules — Next.js, React hooks, accessibility — are the places where ESLint still has no equivalent.

The decision is about whether your ESLint plugins are load-bearing or ceremonial. For a lot of codebases, auditing that list is the most useful thing you'll do all quarter, regardless of which tool you end up with.

For the tooling stack around this, our [npm vs pnpm vs yarn comparison](/blog/npm-vs-pnpm-vs-yarn-2026) covers the package manager layer, and our [TypeScript 7 migration guide](/blog/typescript-7-go-rewrite-migration-guide) covers the compiler upgrade that makes the typescript-eslint conflict relevant. If you're configuring a new project end to end, our [Vitest vs Jest](/blog/vitest-vs-jest-2026) comparison covers the test runner, and [is Tailwind a build tool?](/blog/is-tailwind-css-a-build-tool) maps the rest of the stack.

## Frequently asked questions

### Is Biome faster than ESLint and Prettier?

Yes, substantially. Published benchmarks put Biome at **15–20x faster than ESLint + Prettier**, and 10–25x in other measurements. On a real 4,800-file codebase, ESLint + Prettier took about 28 seconds while Biome took about 1.3 seconds.

### Is Biome a drop-in replacement for ESLint?

No. Biome implements **roughly 85% of typescript-eslint's type-aware rule coverage** and a smaller plugin ecosystem. Framework-specific plugins (Next.js, React hooks, accessibility) may have partial or no equivalents. Run `biome migrate eslint --write` and diff the rule lists before removing ESLint.

### Does Biome support type-aware linting?

Yes, since v2. Biome is the first tool to ship type-aware lint rules that don't rely on the TypeScript compiler, using its own inference engine in Rust (sponsored by Vercel). The coverage is narrower than typescript-eslint's.

### What's the difference between Biome and Oxlint?

Biome is lint + format + import sorting in one binary. Oxlint is linter-only — you still need a separate formatter. Oxlint is faster (about 0.7s vs 1.3s on a 4,800-file codebase) but has fewer rules and alpha-level JavaScript plugin support.

### Should I use Biome for a Next.js app?

Carefully. Next.js ships `eslint-config-next` with framework-specific rules that Biome doesn't fully replicate. Either keep ESLint for the Next.js rules, or run a hybrid — Biome for formatting and general linting, ESLint for the framework-specific rules.

### How do I migrate from ESLint and Prettier to Biome?

Run `bunx biome migrate eslint --write` and `bunx biome migrate prettier --write`. Review the generated `biome.json`, check which rules were ported and which were dropped, remove the old dependencies and editor extensions, then run `biome ci` in CI.

### Why doesn't typescript-eslint work with TypeScript 7?

typescript-eslint v8 declares a peer dependency on `typescript >=4.8.4 <6.1.0`. Pinning it to TypeScript 7 crashes `typescript-estree` with `Cannot read properties of undefined (reading 'Cjs')`, and the tracking issue was closed as not planned. You can pin the lint-time TypeScript to 6.x, or use a linter that doesn't depend on the TypeScript compiler — which is Biome's approach.

### Is ESLint v9 still supported?

No. ESLint v9 reached end of life on **August 6, 2026**. ESLint v10, released February 2026, is the only supported line. v10 removed the legacy eslintrc system — flat config is the only option.

### Can I use Biome and ESLint together?

Yes, and it's a legitimate pattern. Run Biome for formatting and general linting, and keep ESLint for the specific rules Biome doesn't implement. Use `eslint-plugin-oxlint` or equivalent overlap-disabling config if you're running two linters, so the same rule isn't reported twice.

### Is Biome's formatting exactly like Prettier's?

About **97% compatible**. Biome's formatter defaults differ from Prettier's, so the migration command writes every option explicitly to preserve your current output. Expect a small one-time formatting diff on unusual constructs.

### Is Biome free?

Yes. Biome is MIT-licensed and open source. It ships as a single binary with zero npm dependencies.

---

_Auditing a lint setup and not sure whether your ESLint plugins are load-bearing or ceremonial? Red Surge Technology modernizes JavaScript toolchains without breaking CI. [Get in touch](/contact) to discuss your migration._
